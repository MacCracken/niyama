# 0014 — 1.2.1 hardening: honest step budgets, a nesting ceiling, right-sized NFAs and a required-literal prefilter

**Status**: Accepted
**Date**: 2026-12-05 (niyama 1.2.1)

## Context

The 1.2.1 P(-1) review ([`../audit/2026-12-05-audit.md`](../audit/2026-12-05-audit.md))
ran four probe-driven reviews against 1.2.0. None found memory corruption. They
did find four ways to spend far more than niyama's bounds promise:

1. **A step did unbounded work.**
   - bre's and pcre's BACKREF compared up to the subject's length and counted
     one step for it. `\(a*\)b.*\1c` over 240 KB took 26.3 s inside bre's
     1,000,000-step budget.
   - pcre's recursion-loop check walked the whole open-construct chain on every
     recursion: O(depth) per step, 39.6 s for a deep `(?R)` chain.
2. **Compile recursion had no ceiling.** `(?:` emits no instruction, so
   `MAX_INSTRS` never bounded nesting. About 20,000 levels in re2 and 14,100 in
   pcre overflowed the native stack.
3. **Every compile kept about 68 KB for good**, failed compiles included. The
   bump allocator never reclaims, so a consumer compiling per keystroke grew by
   that much per keystroke.
4. **fuzzy normalized a whole subject before its length check**, allocating
   about 28 bytes per byte. 90 MB crashed.

The same pass ported the 1.2.0 single pass to vim, whose search was the last
quadratic one, and targeted the constant factor the 2026-11-03 search issue
left: `line.*005` over 300,000 lines took 1.4 s against GNU grep's 40 ms.

A patch cannot add surface or change answers (ADR 0010). Everything here keeps
every answer and every public name. The review's answer-changing findings went
to a 1.3.0 minor, by the user's decision (audit § Deferred to 1.3.0).

## Decision

**1. A budget bounds time, not just steps.**
- A backreference compare costs one step plus one per 32 bytes compared, and
  is checked before it runs. A byte compare is about 1/30 of a dispatched step.
  (1.2.6: it is charged and checked after it, for the bytes that were equal;
  the whole group was charged even when the compare stopped at its first byte.
  ADR 0015.)
- pcre keeps a per-group register: the bt index of the innermost open RECURSE
  MARK. Each RECURSE MARK saves the value it replaced in its tag word (bits
  40..63, 0 for none), and both pop paths restore it, the way the tag already
  carries `stop`.
- The loop check is O(1). Step counts are unchanged apart from the compare
  charge.

**2. Group nesting has a ceiling.** re2 allows 1,000 levels (Google RE2's and
Go's limit) and pcre 250 (PCRE2's default). Deeper is `*_E_TOO_LARGE`, an
existing code. At about 450 and 590 bytes of stack per level, both fit well
inside a cyrius thread's 2 MiB stack. bre and vim nest only capturing groups,
at most 9. (1.2.4: pcre's conditionals `(?(N)…)` are parsed on a path of their
own and were not counted; they are now. 1.2.6: bre takes more than nine groups
and has re2's ceiling, ADR 0015.)

**3. A compile builds in scratch and publishes a right-sized copy.**
- Each engine compiles into one process-lifetime scratch NFA. On success the
  shared `_nfa_publish` (`src/nfa_edit.cyr`) copies the header, the used
  instructions and class bitmaps, the name table and the literal block (§4)
  into a fresh allocation, and rewrites the header's region offsets.
- The header layout and every `*_OFF_*` value are unchanged. Every reader
  already found the regions through those offsets.
- A compile keeps 376–808 B for a small pattern; a failed compile keeps 0.

**4. A required-literal prefilter in the Pike engines** (bre, re2, vim).
- *Required.* A CHAR that no forward jump passes over lies on every path from
  the start to MATCH, the program's last instruction. A path from below it to
  above it either crosses it or takes an edge that jumps it, and JMP and SPLIT
  are the only branches. A running maximum of forward targets finds every such
  CHAR in one pass.
- *Contiguous.* A CHAR's only successor is the next instruction, so a run of
  required CHARs is a byte string every match contains.
- *What is kept.* Up to four runs of up to 16 bytes ride after the NFA's
  other regions. The run at the program's first consuming instruction is left
  out: the first-byte skip already looks for it, or a leading anchor already
  ends every other start at once.
- *At match time.* A Pike search or match checks that each run occurs in
  `s[from..len)`, and answers -1 before seeding a thread if one does not.
  (1.2.5: it looks for the run's rarest byte with `memchr`, where it looked
  for the first one a byte at a time. The place of that byte and of a second
  one, tested before the whole run is, ride in the run's length word.)
- *Not covered.* bre's backreference matcher, so its step accounting is
  untouched, and pcre, whose lookarounds and `\K` break the "every path"
  argument.

**5. fuzzy normalizes without the heap.** `_fuzzy_nfd` runs the same steps as
stdlib `str_normalize(_, NFD)`: decode, recursive
`unicode_canonical_decomp`, `_uc_canonical_reorder`, encode. It works on
process-lifetime buffers and stops once the output passes
`FUZZY_MAX_TEXT_LEN`. Reordering only permutes, so the length is known first.

## Consequences

- **Positive**
  - The documented DoS bounds hold. Every repro from the audit runs in
    tens of milliseconds:
    - bre backreference: 26.3 s → 22 ms;
    - pcre backreference: 28.7 s → 99 ms;
    - deep `(?R)`: 39.6 s → 75 ms.
  - Deep nesting is refused, not a crash.
  - Compile memory drops about 100-fold.
  - The 300,000-line `grep -c` fixture: `line.*005` 3.3 s → 0.14 s (24×),
    `[0-9][0-9]5 of` 2.1 s → 0.22 s, and vim 13.3 s → 0.14 s. See
    [`../benchmarks.md`](../benchmarks.md) § v1.2.1.
  - Compiles are 25–40% faster in bre and vim. The bench's 8 KB no-match row
    and re2's DoS rows drop about 98%, because their tail literal is absent.
- **Negative**
  - A backreference-heavy search can now run out of budget sooner. The
    budget measures the work it always should have.
  - A subject that holds every required literal pays one extra scan per
    literal. Benches with the literal present moved by +1 to +4%.
  - Patterns nested deeper than 1,000 (re2) or 250 (pcre) that compiled
    before are refused.
- **Neutral**
  - `_nfa_find_lits` assumes JMP and SPLIT are the only branches in the
    three Pike engines; `tests/niyama.tcyr` asserts the shared opcode numbers.
  - The literal block sits after the class bitmaps (bre, vim) or the name
    table (re2), located from the header's own offsets.

## Alternatives considered

- **A per-start backreference budget** (bre). It would stop simple
  backreference patterns failing on subjects past about 330 KB. But the bound
  would become budget × length, which the per-call budget exists to prevent.
  It is rejected and documented instead (API § bre).
- **Reusing only failed NFAs.** It fixes the failed-compile leak, but the
  incremental-search case is dominated by successful compiles, and a
  `free` entry point would be a surface addition.
- **A lazily built DFA for capture-free patterns.** It would close more of the
  GNU grep gap than the literal prefilter, but it is a matcher of its own: an
  ADR and a release, not a patch.
- **A per-start mark-chain walk with a cache keyed on the NFA pointer**
  (pcre). NFA addresses can repeat after `alloc_reset`, so a stale cache could
  answer wrongly. The register in the tag word has no such hazard.
