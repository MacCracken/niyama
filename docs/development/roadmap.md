# niyama — Roadmap

> **Forward-looking only.** Nothing below has shipped. The record of what
> has lives in [`CHANGELOG.md`](../../CHANGELOG.md) — complete from 0.1.0;
> milestones M0–M5 are the 0.1.0 → 0.9.0 entries — with the decisions in
> [`../adr/`](../adr/) and live state (version, toolchain pin, counts,
> consumers) in [`state.md`](state.md). **When an item ships, delete it
> here**; its CHANGELOG entry is the record.
>
> Last swept: 2026-12-29, at v1.2.6.

## Where niyama is

Post-v1.0 and post-fold. All five engines have shipped, the public
`niyama_<engine>_*` surface is frozen
([ADR 0010](../adr/0010-surface-freeze.md)), and cyrius stdlib has vendored
`dist/niyama.cyr` as `lib/niyama.cyr` since cyrius v5.9.0
([ADR 0011](../adr/0011-fold-readiness-and-trigger.md)). That decides where
each kind of change can land:

| Change | Lands in | Rule |
|---|---|---|
| Bug fix, hardening, toolchain pin bump | **This repo** (v1.x patch) — then `dist/niyama.cyr`, then cyrius stdlib's next refold | No new entry points, error codes or opcodes; no behaviour change beyond the fix |
| Additive surface or changed answers a consumer needs | **This repo** as a v1.x **minor**, with an ADR; cyrius re-vendors the fold byte-identical from the tag | Precedents: 1.1.0 (changed pcre answers, ADR 0012), 1.2.0 (bre/re2 surface, ADR 0013). A flag that changes nothing for who does not pass it, and patterns that were refused, went into a patch once: 1.2.6 (ADR 0015). New symbols at the next free slot; existing values immutable |
| Additive surface growth with no niyama-side consumer | **cyrius stdlib's `lib/niyama.cyr`** | New symbols at the next free slot; existing values immutable (ADR 0010 § Post-fold) |
| Anything additive-only cannot express | niyama **v2.0** — new namespace | Speculative; v1.x consumers unaffected |

## Maintenance — v1.x open items

- **Toolchain tracking.** Bump the `cyrius` pin with each cyrius release:
  wipe and re-vendor `lib/` (`rm -rf lib && cyrius deps`), commit the
  regenerated `cyrius.lock`, regenerate `dist/` with `cyrius distlib`, and
  run test + fuzz + a same-boot bench A/B against the old pin (method:
  [`../benchmarks.md`](../benchmarks.md)). Check that cyrius's vendored
  `lib/niyama.cyr` matches the latest tag.
- **POSIX subexpression rules in bre** (and re2 under `RE2_FLAG_LONGEST`).
  Group extents among equal-length matches are the first in priority
  order, not POSIX's subexpression leftmost-longest; and the backreference
  matcher lets an extra empty iteration, or an optional `\{n,m\}` copy,
  match empty, where XBD 9.3.6 forbids a null repetition that is neither
  the only match nor needed for the minimum. Only the second changes an
  overall extent, and only for a backreference to a group repeated with a
  nullable body: `\([ab]*\)\+\1\{1,2\}` over `abaab` matches 5 bytes
  (POSIX: 4; glibc: 0). The issue that asked for leftmost-longest named
  sub-match extents as its second step. ADR 0013 § Consequences.
- **bre / re2 / vim constant factor against GNU grep.** 1.2.1's
  required-literal prefilter took the 300,000-line fixture's `line.*005` to
  60 ms (GNU grep 3.12: 40 ms) and `[0-9][0-9]5 of` to 90 ms (14 ms). What
  remains is per-thread work on lines that do hold the literal: `fixture`
  is 200 ms against 10 ms. 1.2.5 made the scan for the literals up to five
  times cheaper (`line.*005` −24 % instructions), which leaves `fixture` as it
  was. A lazily built DFA for capture-free patterns is the known next step (ADR 0014 § Alternatives); measure with
  `docs/benchmarks.md` § v1.2.1's fixture table.
- **Let CI's lint step gate.** `cyrius lint` reports 0 warnings and
  `cyrius doc --check` 0 undocumented functions over `src/`, `tests/` and
  `fuzz/`, so `cyrius audit` exits 0 and can gate. CI's lint step is still
  advisory (`continue-on-error`, `src/` only, and CLAUDE.md § CI says so),
  and nothing noticed that 1.2.2 and 1.2.3 made `cyrius audit` exit 1 (two
  over-long lines and two undocumented functions in `tests/`, cleared in
  1.2.4). Plain `cyrius lint` exits 0 even with warnings; `cyrius lint
  --strict` exits 2 on one and `--exit-with-count` exits with their number
  (6.8.0), so either is the gate. Changing the rule is a CLAUDE.md edit as
  well as a CI edit.
- **Flag loops → `loop` / `break`.** The engines' scanners and matchers
  use a flag + `continue` (CLAUDE.md § Cyrius Conventions) from an era
  when `break` past a `var` was unreliable; it is not on 6.7.5. Adopting
  cyrius 6.7.x `loop` raises the toolchain floor, so it is a deliberate
  release of its own, measured with the bench A/B, not a drive-by edit.
- **Public constants stay `var`.** The `PCRE_*` / `RE2_*` / … opcode,
  error-code and limit names are frozen surface (ADR 0010); turning them
  into 6.7.x `const` changes what kind of name a consumer sees, and a
  `const` beside a same-name `var` anywhere in a consumer's unit is a hard
  error. Not recommended for v1.x; revisit only with a v2.0 namespace.

## 1.3.0 — the review's answer-changing fixes

The 1.2.1 P(-1) review ([audit](../audit/2026-12-05-audit.md) § Deferred
to 1.3.0, with repros) found these. Each changes answers on valid patterns
or refuses patterns that compile today, which ADR 0010 keeps out of a patch.
On 2026-12-05 the user placed them in a 1.3.0 minor, with an ADR that
amends ADR 0010 where needed.

1. **Group spans after a failed call.** bre, re2, pcre and vim publish group
   0..9 only on success. After a miss, `group_start` / `group_end` report the
   previous match. Clear them.
2. **Reject unsupported escapes.** `_nfa_lit_byte` returns any unknown
   escaped byte as a literal: re2 `^/admin\z` matches `/adminz`, pcre
   `\x41` matches `x41`, vim `\a` is BEL. Refuse them per engine (each
   flavor's own escape set), and make a backslash inside a bre bracket
   literal, as POSIX does (`[^\/]*`). Under `RE2_FLAG_GNU_ANCHORS` re2 knows
   `\<` `\>` `` \` `` `\'` (1.2.6); without it they are among the refused.
3. **Flavor bugs.**
   - vim:
     - very-magic toggles (`\+` `\?` `\=` literal, `<` `>` word bounds);
     - `^` / `$` as anchors after `\(` / `\|` and before `\)` / `\|`
       (and anywhere in `\V`);
     - `\ze` on an untaken branch, and `\ze` before `\zs`;
     - `\{-,m}` dropping m;
     - `\<` / `\>` on Unicode word characters;
     - multibyte bracket members;
     - `^*`.
   - re2: nullable-star extents (`(|a)*`, compile `x*` as `(x+)?` as RE2
     does).
   - pcre:
     - `(?(N)…)` on an open group;
     - `(?i)` backreferences;
     - backreferences to a group still open: a path where the group's last
       end is before its new start fails (since 1.2.4). PCRE2 keeps the
       previous iteration's capture until the group closes, so
       `(?:(a|b\1)x)+` over `axbax` is (0,5) there and (0,2) here; this needs
       its own design note.
   - bre: `[[.a.]]` / `[[=a=]]`.
4. **Strictness.**
   - Refuse invalid class ranges (`[z-a]`, `[a-\d]`).
   - Apply the 1,000 count ceiling to open-ended `{n,}` in re2, pcre and vim.
     (bre's ceiling is 32,767 since 1.2.6, and holds for both.)
   - Accept vim's plain `}` closer, `\{}`, `\{,n}` and reversed counts.
   - Refuse a stacked vim quantifier (`a**`), as vim does.

**Candidate, not yet placed:** refuse a pattern that is not UTF-8, as RE2
does. It compiles today, each bad sequence read as U+FFFD or matched as its
bytes. (The other half, strict reading of the subject, came with the stdlib's
decoder in 1.2.3.) With it: in re2 and vim a backslash before a non-ASCII
character never matches (`\é` against `é`), since the escape emits its first byte
alone and the matcher steps whole characters; from 1.2.3 that holds for an
escaped cut sequence too.

**Candidate, not yet placed:** two from the 1.2.4 review
([audit](../audit/2026-12-22-audit.md) § Recorded).
- re2 reads a non-ASCII bracket member as its bytes, as vim does (item 3 above
  lists vim's): `^[é]$` matches `ã`, and `^[^é]$` refuses it.
- pcre accepts a condition on a group that does not exist: `(?(3)a|b)`
  compiles and takes `b`. PCRE2 refuses the pattern.

## Post-fold extension candidates

These belong to **cyrius stdlib's `lib/niyama.cyr`, not this repo**
(ADR 0010 § Post-fold via cyrius stdlib). They are recorded here so the
question does not have to be re-derived, and so nobody lands them in
niyama-the-repo by accident.

**Pinned** — named in ADR 0010 / ADR 0011:

| Candidate | Source | Gate |
|---|---|---|
| vim backref `\1`–`\9` | [ADR 0009](../adr/0009-backref-review-and-exposure.md) — containment design already written (vim-only, either-or matcher dispatch, pcre-style step limit) | cyim asks |
| `niyama_fuzzy_search_at` | v0.9.0 review A1 — every other engine has `_search_at` | A consumer asks |
| Long `\p{...}` names, Unicode scripts and blocks | v0.9.0 review G3 — short names only today | A consumer asks |
| Full `(?i)` case folding (ß ↔ SS, İ ↔ i̇) | v1.0 semantics-lock test (C2) — 1:1 fold only today | A consumer asks |

**Unpinned** — only if a consumer asks:

- A distinct match-time code for a recursion loop (PCRE2's
  `PCRE2_ERROR_RECURSELOOP`). Since 1.1.0 a recursion that re-enters its
  group at the same position fails that branch
  ([ADR 0012](../adr/0012-pcre-explicit-backtrack-stack.md)); a new error
  code is additive surface, so it would land in cyrius stdlib.
- `_compile_opts` for bre / pcre (review A2; fuzzy and vim have it, and
  re2 since 1.2.0 for `RE2_FLAG_LONGEST`).
- `\A` / `\z` / `\Z` absolute anchors (review G4). Strict-default `^` / `$`
  already behave as `\A` / `\z`; `\Z` has no exact equivalent.
- Numeric `(?N)` recursion syntax (pcre has `(?R)` and `(?P>NAME)`).
- vim mid-pattern mode switching (`\v` `\m` `\M` `\V`) and vim's `\X`
  escape set ([ADR 0006](../adr/0006-vim-engine-abi-and-scope.md)).

**Never** — re2 is structurally backref-free (ADR 0003). (bre took
backreferences in 1.2.0, ADR 0013, when kriya needed them.)

## niyama v2.0 — speculative

Only if an ecosystem need exceeds the additive-only post-fold model. It
would be a new repository or a new top-level namespace; the frozen v1.x
surface stays available to consumers that pin it.

## Deferral rule

Anything deferred during implementation gets a named slot in this file
with a one-line scope note — never a floating "later" (the v0.8.x ladder
rule, [ADR 0008](../adr/0008-unicode-stdlib-pivot-and-reshape.md)).
Pinning is not shipping: a slot with nothing to ship collapses to a
CHANGELOG note.

## Out of scope

- **Cloud / hosted regex services.** niyama is in-process matchers only.
- **Regex-DSL extensions** (e.g. structural regex à la Sam). Possible if a
  consumer asks; not a commitment.
- **Regex generation / inverse regex** (synthesising strings from
  patterns). Distinct enough to warrant its own repo (`viparyaya`?) if
  ever needed.
- **GUI / TUI regex-testing tools.** A consumer concern — cyim could build
  a `:RegexTest` mode.
- **Engine-on-engine recursion** (e.g. a pcre recursive pattern calling
  into re2). Engines stay independent.
- **Replacement-language helpers** (`~`, `&`, `\u` / `\l` / `\U` / `\L`).
  Substitution is the consumer's job; cyim handles its own.
- **Backwards-compat shims for non-AGNOS regex APIs** (e.g. wrapping
  PCRE2's C API). niyama is sovereign Cyrius — a consumer that needs
  PCRE2's wire API wraps it themselves.
