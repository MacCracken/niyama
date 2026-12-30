# 0013 — bre takes GNU operators and backreferences; bre and re2 match leftmost-longest in one pass

**Status**: Accepted
**Date**: 2026-12-05 (niyama 1.2.0)

## Context

kriya (a coreutils-equivalent) has consumed `niyama_bre` and `niyama_re2`
through the cyrius fold since its `grep` shipped. Its `grep`, `find -regex` and
`nl -b p` compile through them. It was not listed as a consumer, so five gaps
it had recorded in its own roadmap since 1.6.x reached this repo only on
2026-11-03, as `docs/development/issues/archive/2026-11-03-niyama-*.md`. All five were
reproduced on 1.1.0 (8df7fb3) built with the 6.7.18 pin.

1. **GNU operators read as literals** (High: a silent wrong answer).
   `\+ \? \| \w \W \s \S \b \B` compiled without error and matched the escaped
   character. `a\+b` matched `a+b` and not `aab`. kriya `grep -c` gave 0 where
   GNU grep 3.12 gave 2, 3, 4, 4 and 1 on its probe lines.
2. **Search was quadratic in line length** (High). `search_at` restarted an
   anchored Pike run at every start offset, and each run could scan to the end
   of the line. `a.*b` over 8,000 `a` took 6.8 s in bre and 7.0 s in re2. re2's
   contract is linear time on untrusted input (ADR 0003), and its search entry
   points broke it.
3. **Leftmost-first, where POSIX requires leftmost-longest** (Medium).
   `a*\(ab\)*` on `ab` matched `a`. `grep -oE 'a|ab'` printed `a`.
4. **The POSIX-literal `*` and a `^` that opens a group** (Medium/Low). `^*`
   matched every line, `\(*a\)` was a syntax error, and `x\(^a\)` matched a
   literal `^`.
5. **Backreferences have a consumer** (Medium). ADR 0009 closed bre
   backreferences permanently, and its first reason was "no identified bre
   consumer with a hard backref need". kriya is one: POSIX `grep`, `sed`,
   `expr` and `nl -b p` take BREs, and XBD 9.3.6 includes `\1`–`\9`. The ADR's
   suggested route, "translate to pcre", does not preserve POSIX semantics: pcre
   is leftmost-first, backtracks on every pattern, and reads the BRE quirks
   differently.

Fixes 1, 3 and 5 need surface that ADR 0010 reserves for releases other than
v1.x patches: new bre opcodes, new error codes, new entry points, and changed
answers (bre match extents, the meaning of `\+`). Three choices went to the
maintainer, who decided on 2026-12-05:

- **Release:** a minor, 1.2.0, not the 1.1.1 patch first planned. It follows
  the 1.1.0 precedent, where changed pcre answers made a minor.
- **Backreferences:** ADR 0009's Option A for bre, a step-limited backtracking
  fallback used only by patterns that contain `\N`. The alternative, a POSIX
  mode in pcre, was declined.
- **GNU operators:** implemented and always on. Not behind a flag, and not
  refused.

## Decision

### 1. bre is POSIX BRE plus the GNU operators

- `\+` (one or more), `\?` (zero or one), `\|` (alternation; an empty branch
  matches the empty string).
- `\w` `\W` (`[[:alnum:]_]` and its complement) and `\s` `\S` (`[[:space:]]`
  and its complement). Byte classes, like every bre class
  (architecture note 003). One bitmap per kind per pattern, so repeated
  escapes do not use up the 64-class cap.
- `\b` `\B` (word boundary / not one), `` \` `` `\'` (start / end of subject),
  joining v0.7.0's `\<` `\>`. New opcodes `BRE_OP_WORDB = 12`,
  `BRE_OP_NWORDB = 13`, `BRE_OP_BOS = 14`, `BRE_OP_EOS = 15`. The assertions
  8..15 are one contiguous range.
- `\{,n\}` is `\{0,n\}`, and quantifiers stack (`a**` is `(a*)*`), as in GNU.
- `\d` stays the literal `d`, which is how GNU reads it. (Until 1.2.6: [ADR 0016](0016-each-flavors-own-escapes-ranges-and-counts.md)
  refuses it. GNU grep warns of it, and a library cannot.)

**Context rules.** These follow glibc's `regcomp`, which GNU sed uses and
which supplies the extents `grep -o` prints:

- `^` is an anchor at the start of a branch (the pattern start, after `\(`,
  after `\|`) and a literal elsewhere. So `^^a` is an anchor followed by a
  literal `^`.
- `$` is an anchor at the end of the pattern and before `\)` or `\|`, and a
  literal elsewhere.
- An anchor takes no quantifier. At the start of a branch and right after an
  anchor, `*` `\+` `\?` are literals (POSIX XBD 9.3.3 for `*`).
- `\{` with nothing to repeat stays `BRE_E_SYNTAX`. POSIX leaves it undefined,
  and glibc reads a literal `{` there.

### 2. bre backreferences run on a separate, step-limited matcher

- `BRE_OP_BACKREF = 16`, with the group index in bits 8..15. When a pattern
  contains one, compile sets `BRE_NFA_HAS_BACKREF` in a new header word
  (`BRE_OFF_FLAGS = 216`; the header grows from 216 to 224 bytes, and readers
  find the instruction and class regions through stored offsets). Each call
  checks the flag once and picks a matcher. A pattern with no backreference
  never reaches the backtracker and keeps the linear-time Pike path.
- **The matcher** is a depth-first backtracker over the same program, on an
  explicit stack shaped like pcre's (ADR 0012): one word per CHOICE or UNDO
  entry. The stack starts at 32 KB, doubles when full, and is capped at 2^24
  words. It is leftmost-longest. At each start offset it tries every path and
  keeps the longest end, stopping early only when a path reaches the end of
  the subject.
- **Bounds.** The step budget is per public call, with default 1,000,000
  (pcre's), set through `niyama_bre_set_step_limit(n)` and observable through
  `niyama_bre_last_step_count()`. A match holds at most 2 stack words per
  step, so under the default it stays below 16 MB.
- **Failing closed.** When the budget or the stack ceiling runs out, the match
  or search reports no match and `niyama_bre_last_error()` returns the new
  `BRE_E_STEP_LIMIT = 6`. A search does not go on to later starts, because a
  start that gave up is not one that cannot match. Since 1.2.0,
  `niyama_bre_last_error()` reports the most recent compile, match or search,
  as pcre's does.
- **Semantics**, the PCRE2 and GNU answers where they agree:
  - A backreference to a group that did not take part fails the path.
  - `\N` must name a group already closed in the current branch or before the
    alternation. Otherwise it is the new compile error
    `BRE_E_BAD_BACKREF = 5`. That covers `\(a\1\)`, `\2` with one group, and
    `\(x\)\|y\1` (glibc resets the closed set per branch).
  - An iteration that matches empty ends its loop and keeps its captures
    (pcre's rule, ADR 0012). The backtracker records where each loop
    iteration started, and the loop's back-edge falls through to the exit when
    nothing was consumed.
- `BRE_E_BACKREF_UNSUPPORTED = 2` is reserved and never emitted, the way
  `PCRE_E_CONDITIONAL_UNSUPPORTED = 5` became after v0.7.0. ADR 0009's bre
  half is superseded. Its vim half stands: vim still refuses backreferences.

### 3. Leftmost-longest: always in bre, opt-in in re2

- **bre** reports the match that starts earliest and, among those, the longest
  (POSIX XBD 9.1). This applies to `match` and `search` alike, and to both
  matchers.
- **re2** stays leftmost-first by default, which is RE2's contract.
  `niyama_re2_compile_opts(pat, flags)` with `RE2_FLAG_LONGEST = 1` selects
  leftmost-longest, the equivalent of Google RE2's `longest_match` option, for
  every call on that NFA. The flags are stored at header offset 232. An
  unknown flag bit is the new `RE2_E_INVALID_FLAGS = 9`. Under the flag, lazy
  quantifiers change group extents only.
- **Group extents** among equal-length matches are those of the first in
  priority order: greedy quantifiers longest-first, alternatives left to
  right. This is not POSIX's subexpression rule. The issue defers that rule to
  a second step (roadmap § Maintenance).

### 4. One Pike pass per search (bre and re2)

- `search_at` seeds a thread for the program start at each step, behind every
  live thread, and stops seeding once a match is found. A search is one
  O(L × m) pass, as in RE2 and Thompson's construction; `a.*b` over 8,000 `a`
  takes about 1 ms.
- **Ordering invariant.** Threads from earlier starts precede threads from
  later ones in every list: seeds go last, and steps keep order. So at a
  shared pc the earlier start wins the dedup, which never costs a match
  because the two threads have the same future. Leftmost-first then needs no
  change. Leftmost-longest records a MATCH that starts earlier, or starts the
  same and ends later, and drops threads that started after the best one.
  Architecture note 005 records the invariant.
- re2 seeds on codepoint boundaries. The old loop tried every byte offset, so
  a match could start inside a UTF-8 sequence: a lone continuation byte in a
  pattern (U+FFFD) matched at offset 1 of `é`. It no longer does.
- **Constant factors.** The issue's 300,000-line `grep -c` table is measured
  per line, where the quadratic term is small. Two changes:
  - When the program begins with a literal byte (SAVEs, then a CHAR), a search
    skips to that byte while no thread is live, and plants no seed elsewhere.
  - A thread carries the save slots its pattern uses (2 per group plus
    group 0), not all 20.

### 5. Surface added (an amendment to ADR 0010)

| Kind | Added |
|---|---|
| bre entry points | `niyama_bre_set_step_limit(n)`, `niyama_bre_last_step_count()` |
| re2 entry points | `niyama_re2_compile_opts(pat, flags)` |
| bre error codes | `BRE_E_BAD_BACKREF = 5`, `BRE_E_STEP_LIMIT = 6` (match-time); `2` now reserved |
| re2 error codes | `RE2_E_INVALID_FLAGS = 9` |
| re2 flags | `RE2_FLAG_LONGEST = 1` |
| bre opcodes | 12 `WORDB`, 13 `NWORDB`, 14 `BOS`, 15 `EOS`, 16 `BACKREF` (0–11 unchanged) |
| Capacity | bre backtrack stack 32 KB → ≤ 2^24 words; bre step limit default 1,000,000 |

ADR 0010's frozen semantic invariants 2 ("bre cannot accept backref") and 5
("Pike NFA engines are linear-time-guaranteed") change as follows:

- **Invariant 2:** bre accepts backreferences, and patterns that contain them
  run on a step-limited backtracker.
- **Invariant 5:** bre is linear-time for every pattern without a
  backreference. re2 and vim remain linear-time for every accepted pattern.
  re2 is unchanged by this ADR, except that its search now actually meets the
  guarantee.
- **Invariant 4** ("pcre is the only backtracking engine") becomes: pcre and
  bre's backreference path are the only backtracking code.

Every other frozen value keeps its number.

## Verification

- **Against GNU sed 4.10 (glibc regex).** `sed -n 's/RE/[&]/p'`, `LC_ALL=C`,
  was compared with niyama bre's leftmost extent:
  - 54 hand-picked cases (every example in the five issues) all agree.
  - 9,000 random GNU-operator patterns × subjects: 8,420 agree. Of the 634
    differences, 633 are the deliberate `\{`-with-nothing-to-repeat refusal.
    The last is a glibc error: `[^a]*\B` on `ac acc` reports an empty match at
    offset 2, which is a word boundary.
  - 9,000 backreference-heavy cases: 8,608 agree, 1 gave up on its budget
    (a pattern that cannot match, with nested repetition), and 435 are the
    `\{` refusal. The other 10 cases come from 4 patterns, each referencing a
    group repeated with a nullable body. Neither engine applies POSIX's
    null-repetition rule there. On `\([ab]*\)\+\1\{1,2\}` over `abaab`, niyama
    keeps an extra empty iteration and matches all 5 bytes; glibc answers the
    empty string, though a 4-byte match exists. Recorded in § Consequences.
- **Internal differentials** (`fuzz/bre.fcyr`, `fuzz/re2.fcyr`, and 60,000
  extra random cases per engine run once):
  - The single pass equals 1.1.0's algorithm (an anchored run at each start
    offset), in both re2 modes.
  - bre's Pike path equals its backtracker on `P\(\)\N`.
  - re2's longest mode never moves the start, and never ends before
    leftmost-first does.

## Consequences

- **Positive.** GNU-written BREs mean what their authors wrote, and the
  silent wrong answer is gone. POSIX utilities on niyama get POSIX extents
  and backreferences. re2's search meets its linear-time contract, which
  daimon's pattern gates rely on. Searches are faster across the bench (bre
  and re2 search rows −26% .. −94%), and the issue's 300,000-line `grep -c`
  rows are 2.9–6.8× faster.
- **Negative.** bre becomes a two-matcher engine, with a second audit surface
  — the cost ADR 0009 weighed. A backreference pattern can be exponential
  until the step budget stops it, so a consumer that runs untrusted patterns
  must either check `BRE_E_STEP_LIMIT` or keep untrusted input on re2. The
  meaning of `\+ \? \| \w \W \s \S \b \B`, `` \` ``, `\'` and of `^`, `*`
  after `\(` changes for anyone who relied on the old literal readings. The
  bre match extents change wherever leftmost-first and leftmost-longest
  differ.
- **Known divergence.** XBD 9.3.6 says a repeated subexpression "shall not
  match a null expression unless this is the only match for the repetition or
  it is necessary to satisfy the exact or minimum number of occurrences".
  niyama's backtracker lets an extra empty iteration (pcre's rule) or an
  optional `\{n,m\}` copy match empty. That changes a backreference's text,
  and so the extent, only when the backreference names a group repeated with
  a nullable body. glibc is inconsistent on the same cases. This is filed as
  open work with POSIX subexpression extents, not shipped half-done.
- **Neutral.** vim's search still restarts at every offset, the same
  quadratic loop. vim was not in the issues; the roadmap records it.

## Alternatives considered

- **Refuse the GNU operators** (`BRE_E_GNU_EXTENSION`). This ends the silent
  answer but leaves every GNU-written pattern refused. Declined by the
  maintainer.
- **GNU operators behind `niyama_bre_compile_opts`.** This keeps old literal
  readings for anyone who relied on undefined behavior, but makes every POSIX
  utility opt in to what its users expect. Declined.
- **A POSIX-BRE mode in pcre** for backreference patterns. This would need a
  second syntax and leftmost-longest in pcre, a larger change than a bre-local
  backtracker over bre's own program. Declined.
- **GNU grep's dfa.c context rules** instead of glibc's. In dfa.c a quantifier
  after a mid-pattern anchor quantifies it (`a\<*` is `a(\<)*`). In glibc it
  is a literal. GNU grep line selection and `grep -o` can disagree on such a
  pattern. glibc is what sed and `-o` extents use, and the only GNU reference
  installed here, so it wins. Both agree on every case in the issues.
- **Ship it as 1.1.1.** That was the plan first asked for, but ADR 0010
  limits v1.x patches to bug fixes with no new surface. Changed answers plus
  new surface are a minor, as 1.1.0 was.
