# niyama — Current State

> Refreshed every release. CLAUDE.md is preferences/process/procedures
> (durable); this file is **state** (volatile).

## Version

**1.3.1** — cyrius 6.8.8 and its optimized build, cut 2027-01-01. A patch: no surface change and no changed answer.
- **A program can have niyama optimized**, by its own switch, `cyrius build --release` (x86_64 Linux, Intel macOS, agnos).
- **Bench**, in instructions, 1.3.0 on its pin → 1.3.1 → optimized: bre −10.5 % → −42 %, re2 −9 % → −37 %, pcre −7 % →
  −35 %, fuzzy −8 % → −61 %, vim −8 % → −39 %. The whole library 549,280 → 545,168 → 483,728 bytes: 352 KB are data,
  nearly all Unicode tables.
- **Inside:** functions that gave a second value through a global return two; six private names are gone.
- **Gates:** tests 2,131 and fuzz 1,729, unchanged; CI runs both in the optimized build too. No issue is open.

See CHANGELOG § 1.3.1.

Before it: **1.3.0** — a pattern means what its flavor means by it, or it is refused; pin cyrius 6.8.7, cut 2026-12-30. A minor: the
answer-changing findings of the 1.2.1 review ([ADR 0016](../adr/0016-each-flavors-own-escapes-ranges-and-counts.md)).
⚠ The CHANGELOG lists what is refused now and what answers something else.
- **All four regex engines:** no groups after a call that finds nothing; an escape that the engine does not have is
  `*_E_BAD_ESCAPE`; `[z-a]` is refused.
- **re2 and vim:** a character past ASCII in a bracket is one character; a loop on nothing ends as in RE2 and in vim.
- **pcre:** a group is set when it closes, `\1` under `(?i)` takes either case, a condition on a missing group is refused.
- **bre:** a backslash in a bracket is a character; `[[.a.]]` and `[[=a=]]` are an a.
- **vim:** its own very magic toggles, anchors, braces, `\ze`, and `\<` `\>` past ASCII.
- **Gates:** tests 1,398 → 2,131 (`tests/flavor_rules.tcyr`), fuzz unchanged. No issue is open.

See CHANGELOG § 1.3.0.

Before it: **1.2.6** — kriya's three issues of 2026-12-24; pin cyrius 6.8.6, cut 2026-12-29. A patch with one new public name
([ADR 0015](../adr/0015-gnu-anchors-in-re2-and-lifted-bre-limits.md)); no pattern that compiled answers anything else.
- **re2:** `RE2_FLAG_GNU_ANCHORS = 2` gives `\<`, `\>`, `` \` `` and `\'` GNU's meaning. ⚠ The caller has to pass it.
- **bre:** more than nine groups (the first nine capture), counts to 32,767, and `x\{0\}*` compile.
- **Step budget** (bre, pcre): a backreference compare is charged for the bytes it read.
- **The skip to a match's first byte** looks past anchors (bre, re2): `\<foo\>` over the fixture −85 % instructions.
- **Gates:** tests 1,340 → 1,398, fuzz unchanged. No issue is open.

See CHANGELOG § 1.2.6.

Before it: **1.2.5** — bre, re2 and vim look for a pattern's literals a word at a time; pin cyrius 6.8.4, cut 2026-12-26. No
surface change and no changed answer.
- **The literal test** looks for a literal's rarest byte by `memchr`, with short stretches a byte at a time; **the skip**
  to the next first byte walks 16 bytes, then calls `memchr`.
- **Gates:** tests 1,297 → 1,340 (`tests/literal_search.tcyr`: subjects that end where their page does), fuzz unchanged.
- **Bench**, in instructions on x86_64: the fixture's `line.*005` −24 %, a 256-byte search without the literal −72 %, no row
  of 16 bytes and up over +5 %; where the guess of the rare byte is wrong, up to +121 %. Not timed (shared box).

See CHANGELOG § 1.2.5.

**1.2.4** — ten repairs, eight in pcre ([audit](../audit/2026-12-22-audit.md)); pin cyrius 6.8.0, cut 2026-12-22. No
surface change; ⚠ some pcre answers change, each to PCRE2's except where noted in the CHANGELOG.
- **Memory and crashes:** a crafted pattern no longer writes past pcre's loop slots, and conditionals count toward the
  250-group nesting cap.
- **Answers:** `(?P>NAME)` into a counted group runs its body once, `(?<x>…){0}` can be called, a backreference inside
  its own group fails its path instead of the search, and a loop in a repeated lookahead does not stop early.
- **Budget:** a pcre search ends when its step limit does, and neither a start nor a `(?P>NAME)` does work outside it.
- **Scratch:** a refused lazy init keeps its blocks (all engines); a pcre recursion works after `alloc_reset()` on cx /
  agnos.
- **Gates:** tests 1,214 → 1,297, fuzz 1,727 → 1,729. Bench not measured (shared box).

See CHANGELOG § 1.2.4.

**1.2.3** — text that is not UTF-8 is read strictly, through the stdlib's decoder from cyrius 6.7.23, and `\p{..}` /
`(?i)` follow Unicode 18.0.0; pin cyrius 6.7.23, cut 2026-12-19. No engine source change and no surface change; ⚠ answers
change on text that is not UTF-8. Before it: **1.2.2** — the engines' lazy scratch outlives `alloc_reset()` (a private mapping natively; cx / agnos the global
heap with a reset count), pin cyrius 6.7.19, cut 2026-12-12. Before it: **1.2.1** — the P(-1) sweep before the 1.3.0 band, cut 2026-12-05
([audit](../audit/2026-12-05-audit.md),
[ADR 0014](../adr/0014-hardening-budgets-nesting-compile-scratch-literals.md);
the user tags it). A patch: no surface or header change, no answer change
except vim no longer starting a match inside a UTF-8 character.
- **Hardening:**
  - backreference compares are charged per 32 bytes (bre, pcre);
  - pcre's recursion-loop check is O(1);
  - group nesting is capped (re2 1,000, pcre 250);
  - counts saturate (re2, pcre, vim);
  - every allocation is checked.

  The audit's DoS repros went from 26–40 s to under 0.1 s.
- **Memory:**
  - a compile keeps a right-sized NFA (376–808 B for a small pattern, was
    ~68 KB) and a failed one keeps nothing;
  - fuzzy NFD runs on fixed buffers (a 90 MB subject crashed; ~1 KB was
    kept per non-ASCII search);
  - fuzzy search no longer allocates.
- **vim single-pass search** (quadratic before) with codepoint-boundary
  seeds.
- **Required-literal prefilter** in the Pike engines: the 300,000-line
  fixture's `line.*005` 1.4 s → 60 ms (GNU grep 40 ms).
- **Gates:** tests 1,031 → 1,157, fuzz 1723 → 1727, lint 21 → 0 warnings,
  undocumented functions 150 → 0. Bench: 64 rows, median −1.5%, worst
  +4.6%.
- **Downstream:** cyim (1,521 assertions) and kriya (1,166 assertions plus
  its grep / nl / find smokes) are unchanged on the new dist. kriya's own
  `grep -c 'line.*005'` over the fixture: 1,593 → 135 ms.
- **Deferred by the user to 1.3.0:** the review's answer-changing fixes
  (roadmap § 1.3.0).
- The resolved kriya issues moved to `issues/archive/`.

See CHANGELOG § 1.2.1.

**1.2.0** — kriya's five bre / re2 issues repaired, cut 2026-12-05
([ADR 0013](../adr/0013-bre-gnu-operators-backrefs-leftmost-longest.md);
the user tags it). A minor, not a patch: it adds surface and changes bre
answers.
- **Single-pass search** in bre and re2: one O(L × m) Pike pass instead of a
  run per start offset (quadratic; `a.*b` over 8,000 bytes 6.8–7.0 s →
  ~1 ms). re2 seeds on codepoint boundaries. Plus a first-byte skip and
  per-pattern save-slot counts.
- **bre = POSIX BRE + GNU operators** (`\+ \? \| \w \W \s \S \b \B`,
  `` \` `` `\'`, `\{,n\}`, stacked quantifiers), glibc context rules for
  `^` `$` `*`, **leftmost-longest**, and **backreferences** on a step-limited
  backtracker (`niyama_bre_set_step_limit`, `niyama_bre_last_step_count`,
  `BRE_E_BAD_BACKREF = 5`, match-time `BRE_E_STEP_LIMIT = 6`; code 2
  reserved). bre opcodes 12–16.
- **re2**: `niyama_re2_compile_opts(pat, RE2_FLAG_LONGEST)` for
  leftmost-longest; `RE2_E_INVALID_FLAGS = 9`. Default stays
  leftmost-first.
- **Pin:** `6.7.5` → `6.7.18`; `lib/` re-vendored (31 files, 22 changed,
  `deps --verify` clean); `dist/` regenerated (sidecar unchanged: 4 leaves).
- **Gates:** tests 844 → 1,031, fuzz 1715 → 1723, all green; checked
  against GNU sed 4.10 on 18,054 cases. Bench: every bre / re2 search and
  match row −26% .. −94%; pin A/B mean +0.16%. Lint (21) and undocumented
  functions (150) unchanged.

See CHANGELOG § 1.2.0.

**1.1.0** — the pcre explicit heap backtrack stack, cut 2026-10-08 (the
W2 stdlib wave to cyrius 6.7.5; the user tags it).
- **pcre matcher:** one loop over a process-lifetime stack instead of
  native recursion ([ADR 0012](../adr/0012-pcre-explicit-backtrack-stack.md)).
  Matching depth no longer grows with the subject, so the 1.0.x false
  negatives and wrong match starts past ~250 positions are gone (`.*z`
  over 300 `a` + `z` now searches to 0, not 46). The step limit is the only
  bound; the stack's 2^24-word ceiling is out of reach under the default.
- **New loop rules,** replacing what the depth bound did by accident: an
  empty iteration ends its loop (PCRE's rule; only nullable loops are
  instrumented), and a recursion that re-enters its group at the same
  position fails that branch.
- **`PCRE_E_DEPTH_EXCEEDED`** now reaches `niyama_pcre_last_error()` after a
  match or search, and `search_at` fails closed at a start that gave up.
- **Pin:** `6.6.18` → `6.7.5`; `lib/` re-vendored (31 files, `deps --verify`
  clean); `dist/` regenerated (sidecar unchanged: 4 leaves).
- **CI:** toolchain installed through cyrius's checksum-verifying
  `install.sh` from the pinned tag; fuzz and fmt gate; lint is advisory;
  the smoke banner is checked against `VERSION` (it read 1.0.12 through
  1.0.13).
- **Gates:** tests 776 → 844, fuzz 1689 → 1715, all green. Bench: 13 pcre
  rows mean −22.1%, none slower beyond ±5%; pin A/B mean −1.34%.

See CHANGELOG § 1.1.0.

**1.0.13** — cyrius 6.6.18 pin and `dist/` regeneration, shipped
2026-10-06. No engine source changes.
- **Pin:** `6.6.6` → `6.6.18`; `lib/` re-vendored by `cyrius deps` (31
  files, `deps --verify` clean).
- **Sidecar:** the 6.6.18 `distlib` derives `dist/niyama.deps` from the
  compile-verify alone: 9 → 4 leaves (`unicode alloc string str`; `fmt`,
  `io`, `vec`, `syscalls`, `assert` dropped).
- **Requires block:** `dist/niyama.cyr` now includes its own leaves, so
  `include "dist/niyama.cyr"` alone compiles. Pinned by
  `tests/niyama_raw_include.tcyr`, which CI also builds with
  `cyrius build --no-deps`.
- **Gates:** tests 773 → 776, all green.

See CHANGELOG § 1.0.13.

**1.0.12** — toolchain and dependency refresh, shipped 2026-09-23. No
engine source changes; `dist/niyama.cyr` changed only in its version
header.
- **Pin and `lib/`:** pin `6.6.2` → `6.6.6`. `lib/` was wiped and
  re-vendored with `cyrius deps` (110 → 30 files, byte-identical to the
  6.6.6 snapshot).
- **Lock and CI:** `cyrius.lock` is now a real lock, and CI/release check it
  with `cyrius deps` + `cyrius deps --verify` (see § Toolchain).
- **Actions:** moved to their Node 24 majors, because GitHub removed the
  Node 20 runtime on 2026-09-23.
- **aarch64:** the release aarch64 binary is restored. It was silently
  skipped from 1.0.3 through 1.0.11 because the gate named the pre-6.0
  `cc5_aarch64`.
- **Gates:** tests 773 and fuzz 1689 are unchanged, all green. The bench A/B
  (6.6.2 vs 6.6.6) has no regression: 58 rows, mean −0.16%, none beyond
  ±5%. DCE binary 323,432 → 323,624 B.
- **Roadmap:** rewritten to be forward-looking only.

See CHANGELOG § 1.0.12.

**1.0.11** — toolchain pin `6.6.0` → `6.6.2`, shipped 2026-09-12. No
engine source changes. `tests/{bre,re2,pcre,vim}.tcyr` continuation lines
were reflowed to `cyrius fmt`'s style, which cleared the one `audit` fmt
finding.

**1.0.10** — refactor release shipped 2026-09-08. Lands the
cross-engine duplication v1.0.9's audit identified but deferred. New
shared module **`src/nfa_edit.cyr`** holds the NFA-blob edit primitives
every engine had its own byte-identical copy of; six primitives went
from four implementations to one, two from four to two (pcre keeps
extended versions — it has five more branch-carrying opcodes plus
COND, whose arg1 is a group index that must not relocate). The
per-engine `_<engine>_*` entry points remain thin delegates, so all
~183 call sites and the per-engine naming are untouched. **No
behaviour change**: no engine semantics, no error codes, no public
surface. Code lines 5293 → 5178 (−115); raw lines +37 because the
shared module carries the layout/ordering documentation four anonymous
copies never had. Tests 741 → **773** (recorded at the time as
747 → 779 — see § Tests) — `tests/niyama.tcyr` is now the
cross-engine invariant suite, pinning `OP_JMP`/`OP_SPLIT` numbering
across all four engines because the shared relocation code identifies
branches by those numbers. Bench: 53 rows, **0 over ±5%**, mean
+0.68%. See CHANGELOG § 1.0.10.

**1.0.9** — P(-1) hardening pass shipped 2026-09-08. Audit,
refactor, optimization and security sweep. **One CRITICAL and eight
HIGH findings, all fixed** — a heap out-of-bounds write via a crafted
nested-`?` pattern (all four engines' shift-based growth paths bypassed
the `MAX_INSTRS` ceiling), three unbounded unreclaimable heap-growth
sites (per-start-position and per-backtrack `alloc()` on a bump
allocator that never frees — measured 6.4 MB and 45.7 MB retained,
both now 0), a catastrophic-backtracking guard that was `(len+1)x`
weaker than documented, and `{n,m}` compiled by re-parsing the atom
(corrupting capture numbering and falsely rejecting `(a){10}` /
`(?<x>a){2}` in all four engines). Plus 6 MEDIUM and 6 LOW. Every
finding was reproduced with a compiled probe before repair.
**All 53 bench rows faster or neutral, 0 regressions, mean −14.29%** —
a side effect of removing locked `alloc()` calls from the matcher hot
loop. Tests 661 → **741 assertions** (recorded at the time as 747 —
see § Tests). Two confirmed findings were
rejected on measurement. See CHANGELOG § 1.0.9 and
[`../audit/2026-09-08-audit.md`](../audit/2026-09-08-audit.md).

**Known limitation at 1.0.9 (fixed in 1.1.0)**: `_pcre_match_run`
recursed natively per input position, so `PCRE_MAX_DEPTH = 256` capped
consuming quantifiers at ~250 positions — `a*$` over 300 bytes reported
no match. The "mitigation", `PCRE_E_DEPTH_EXCEEDED = 12`, never reached
`niyama_pcre_last_error()` (see the audit's 2026-10-08 correction).
1.1.0 replaced the recursion with an explicit heap stack (ADR 0012).

**1.0.8** — maintenance patch shipped 2026-09-07. Toolchain pin
bumped 6.5.29 → 6.6.0 (wrapper-drift catch-up) and the vendored
`lib/` re-synced from the 6.6.0 snapshot. No engine source changes;
`dist/niyama.cyr` byte-identical but for its version header.
9 stdlib files changed content (`fmt`, `io`, `unicode/casefold`,
`unicode/normalize`, 5 × `syscalls_*`); the two `unicode` ones are
comment/whitespace only. Three undeclared stale files
(`atomic`, `fnptr`, `result`) dropped from `lib/` — they now resolve
from the snapshot, as `lib/bench.cyr` always has. Fixed
`tests/niyama.bcyr`, which had never compiled (called a `bench()`
that stdlib does not expose). DCE binary 323,416 B → 323,432 B
(+16 B). Tests/fuzz/bench all green, no regressions.
See CHANGELOG § 1.0.8.

**1.0.7** — maintenance patch shipped 2026-08-19. Toolchain pin
bumped 6.4.64 → 6.5.29 (wrapper-drift catch-up); no engine source
changes, `dist/niyama.cyr` byte-identical but for its version
header. Fixed a pre-existing 2-byte `.rodata` over-read in the
`src/main.cyr` smoke banner (write length 87 vs an 85-byte
literal, LOW severity, outside the frozen engine surface) and
un-pinned that banner's hardcoded `1.0.0` version string.
The smoke binary grew 4,544 B → 401,240 B across the bump —
**not** a regression: cyrius ≤ 6.5.15 silently ignored
`[deps] stdlib` auto-include, and 6.5.16 fixed it, so the declared
stdlib (incl. the ~307 KB `lib/unicode/*_data.cyr` tables) is now
actually linked. niyama was never affected functionally — all
`.tcyr` files and engine consumers use explicit `include` lines.
Tests/fuzz/bench all green. See CHANGELOG § 1.0.7.

**1.0.1** — fold-trigger release shipped 2026-05-06. ADR 0011
**triggered**: cyrius v5.9.0 vendored `dist/niyama.cyr` from this
tag byte-identical as `lib/niyama.cyr`. v1.0.1 also corrected the
v1.0.0 dist defect (the manifest-scaffold `include` shape) by
wiring `[lib] modules = [...]` in `cyrius.cyml` and regenerating
via `cyrius distlib`. niyama-the-repo enters fold-maintenance:
v1.x patches still land here, propagate via cyrius update;
post-fold extensions land in cyrius stdlib's vendored copy.

**1.0.0** — fold-ready release shipped 2026-05-05. Public surface
locked per ADR 0010 + ADR 0011. niyama-the-repo enters maintenance
mode; v1.x patches are bug-fix only. Post-fold extensions land in
cyrius stdlib's vendored `lib/niyama.cyr` once the fold trigger
fires (consumer #2 materializes; cyim is #1).

v1.0 sweeps the v0.9.0 review remainders: `(?i)ß` semantics-lock
test, recursion+lookaround nesting tests, empty-pattern tests
across all 5 engines, fold ADR 0011, public API reference at
`docs/api/`, the 5 deferred CLAUDE.md sections, working-doc
cleanup. No engine code changes vs v0.9.0.

**0.9.0** — M5 P(-1) hardening + surface freeze release shipped
2026-05-05. Last release before v1.0 fold-ready. Per ADR 0010,
the public `niyama_<engine>_*` API surface locked. The 9-step
P(-1) pass ran clean: no CRITICAL/HIGH security findings, no
bench regressions (all 47 measurements within ±2.5% of v0.8.0
baseline).

**v0.8.0** — M4.5 completion release shipped 2026-05-05. Per ADR 0008
(Unicode-stdlib pivot + sub-release collapse), every remaining M4.5
deferral landed: `\p{L}` for re2/pcre/vim, multi-byte literal
pattern chars, `(?i)` Unicode case-fold upgrade, fuzzy NFD via
stdlib `str_normalize`, fuzzy exact-start recovery, vim →
posix_classes refactor, pcre lookbehind (fixed-width), pcre
recursion `(?R)` / `(?P>NAME)`. v0.8.1 collapsed (no release);
backref question moved to v0.9.0 review (resolved as ADR 0009).

**v0.8.x ladder rule.** Any feature deferred *out of v0.8.0 during
implementation* gets a pinned v0.8.x slot in `roadmap.md`, not a
floating "post-v1.0 / vN.0 maybe" note. Pins don't force releases —
slots that don't warrant a tag collapse to a CHANGELOG note.
Established post-v0.7.0; prevented silent roadmap shrinkage and
release-tag dust through the v0.8.0 → v0.9.0 → v1.0 sequence.

## Toolchain

- **Cyrius pin**: `6.8.8` (in `cyrius.cyml [package].cyrius`).
  Floor remains `5.8.65` for stdlib `lib/unicode/` per ADR 0008
  (categories at .49, casefold at .50, normalize at .51, codec
  lift at .55, NFKC/NFKD at .60). Bump history: `5.8.42`
  post-v0.7.0 → `5.8.65` for v0.8.0 (per ADR 0008) → `5.11.4`
  at v1.0.2 (for `: i64` return-type syntax) → `6.0.1` at v1.0.3
  → `6.1.27` at v1.0.4 → `6.2.1` at v1.0.5 → `6.4.64` at v1.0.6
  → `6.5.29` at v1.0.7 → `6.6.0` at v1.0.8 → `6.6.2` at v1.0.11
  → `6.6.6` at v1.0.12 → `6.6.18` at v1.0.13 → `6.7.5` at v1.1.0
  → `6.7.18` at v1.2.0 → `6.7.19` at v1.2.2 → `6.7.23` at v1.2.3 (from which
  the bundle on its own needs 6.7.23: its requires block names that
  release's new `lib/unicode/` files) → `6.8.0` at v1.2.4 → `6.8.4` at v1.2.5
  → `6.8.6` at v1.2.6 → `6.8.7` at v1.3.0 → `6.8.8` at v1.3.1 (the first
  with an optimized build, which CI's step for it needs; the bundle on its
  own still compiles on 6.7.24).
  Each matched the installed wrapper at the time, and none required an
  engine source change. niyama adopts no 6.7.x syntax (no `const`,
  `bool`, `loop` or if-expression); only the pin moved.
- **The pin selects the compiler.** When the pin differs from the
  running wrapper, the wrapper re-execs `~/.cyrius/versions/<pin>/bin/cyrius`,
  which builds with its own sibling `cycc`. That has held for pinned
  wrappers from 6.5.44 on (cyrius CHANGELOG 6.5.47), and was measured at
  v1.0.12: under the 6.6.2 pin, `cyrius build -v` reports
  `versions/6.6.2/bin/cycc`. A bump is therefore a real compiler change.
  The "advisory" behaviour recorded at v1.0.8 was true only because its
  6.5.29 pin predated that fix.
- **Re-vendor `lib/` by wiping it: `rm -rf lib && cyrius deps`.** On 6.6.6
  that vendored 30 files (39 on 6.8.8): the declared leaves plus their transitive
  includes (`atomic`, `fnptr`, `result`, `args_*`). It is also exactly
  what CI vendors. The alternatives differ:
  - `cyrius lib sync` copies only the 25 files behind the declared leaves,
    and syncing over an existing `lib/` leaves transitive modules stale.
    At v1.0.8 that would have mixed two `Result` ABIs.
  - `cyrius update` copies the whole 111-file snapshot. That is how
    `lib/` held 110 files before v1.0.12.

  Undeclared modules such as `lib/bench.cyr` resolve from the pinned
  snapshot.
- **`cyrius.lock` is a real integrity record (v1.0.12).** It holds one
  sha256 per vendored file plus a `cyrius <pin>` trailer, committed.
  - `cyrius deps` re-locks silently when the pin changes.
  - Under an unchanged pin, it refuses any file whose snapshot disagrees
    with the lock (the cyrius 6.6.4 guard). Only `--relock` accepts that.
  - `cyrius deps --verify` checks `lib/` against the lock. CI and release
    run `cyrius deps` followed by `cyrius deps --verify`.
  - The pre-1.0.12 comment-only stub and CI's `--no-lock` are retired. The
    0-byte-truncation bug they worked around was fixed in cyrius 6.0.2, and
    on 6.6.x every `build` / `test` / `bench` / `fuzz` / `distlib` /
    `audit` run rewrites a stub lock anyway.
- **`cyrius audit` exits 0** (since 1.2.1; not at 1.2.2 and 1.2.3). Its default mode sweeps fmt,
  lint, docs, tests and bench over `src/`, `tests/` and `fuzz/`. Any lint
  warning or undocumented public function sets exit code 1.
  - Through 1.2.0 there were 21 warnings (16 over-long lines, 5 blank-line
    runs) and 150 undocumented functions.
  - 1.2.1 cleared both: every function carries a doc comment, and long
    bench literals are built at runtime, byte-identical.
  - fmt has been clean since 1.0.11 and gates CI since 1.1.0.
  - 1.2.2 and 1.2.3 each brought one over-long line and one undocumented
    `main` back in `tests/`; 1.2.4 cleared them.
  - CI's lint step is still advisory and `src/` only. Plain `cyrius lint`
    exits 0 on warnings; `--strict` and `--exit-with-count` do not (roadmap
    § Maintenance).
- **CI installs the toolchain through cyrius's `install.sh`** (1.1.0),
  fetched from the pinned tag, which refuses a tarball whose published
  checksum is missing or wrong. Replayed on a fresh `HOME` against 6.7.5:
  "checksum verified"; with a prior install present it also verifies the
  signed `SHA256SUMS`.
- **The `description`-truncation bug did not reproduce on 6.6.6.** At
  v1.0.8, `cyrius build` / `cyrius deps` were seen cutting `cyrius.cyml`'s
  `description` at the first `;`. At v1.0.12, every command run in this
  tree left the field byte-identical. A `git diff cyrius.cyml` after
  toolchain runs is still cheap insurance.
- **`[deps] stdlib` auto-include only works from cyrius 6.5.16.**
  Every toolchain through 6.5.15 silently ignored manifest-declared
  stdlib deps — a probe calling `unicode_category()` with no
  explicit `include` drew `warning: undefined function` (a warning,
  **not** an error) on 6.4.64 / 6.5.10 / 6.5.14 / 6.5.15, and links
  correctly on 6.5.16 onward. This is why the v1.0.7 smoke binary
  went 4,544 B → 401,240 B: the declared stdlib is now genuinely
  linked, ~307 KB of it the `lib/unicode/*_data.cyr` tables.
  **niyama never relied on the broken path** — all `tests/*.tcyr`
  and engine consumers name their stdlib modules with explicit
  `include` lines, and `src/main.cyr` references no stdlib at all.
  Consequence to remember: 6.5.16+ links every declared module
  whether or not the entry point uses it, so the smoke binary
  carries tables it never calls. Library consumers are unaffected —
  the shipped artifact is the `dist/niyama.cyr` source bundle.

## Source

- `src/main.cyr` — smoke entry (prints identity banner).
- `src/test.cyr` — top-level test entry per `[build].test`.
- **`src/nfa_edit.cyr`** — shared NFA-blob edit primitives (v1.0.10).
  `_nfa_shift_right`, `_nfa_patch_arg1/2`, `_nfa_shift_targets_one`,
  `_nfa_tmpl_save`, `_nfa_tmpl_reloc`, `_nfa_zero_class`,
  `_nfa_lit_byte`; since 1.2.1 also `_nfa_publish` (the right-sized copy of
  a compiled program), `_nfa_range_dash`, and the required-literal analysis
  and check (`_nfa_find_lits`, `_nfa_lits_ok`); since 1.2.5 `_nfa_next`, the
  far half of the first-byte skip; since 1.3.0 `_nfa_nullable` (can a
  loop's body match nothing) and the brackets' ranges of characters
  (`_nfa_rng_add`, `_nfa_rng_has`). Takes `instr_base` explicitly
  rather than reading an engine global, which is what makes sharing
  possible. **Must come first** in `[lib] modules` and in every
  test/fuzz/bench include list — Cyrius is single-pass. 570 lines.
- **`src/posix_classes.cyr`** — shared POSIX bracket-class fillers
  + name recognizer (v0.7.0). vim folded onto this module at v0.8.0.
- **`src/unicode_props.cyr`** — shared `\p{NAME}` / `\P{NAME}`
  parser + GeneralCategory bitmask lookup (v0.8.0). Used by
  re2/pcre/vim. Backed by stdlib `lib/unicode/categories.cyr`.
  150 lines.
- **`src/bre.cyr`** — POSIX BRE engine (M1, +`\<\>` and POSIX
  classes from v0.7.0; GNU operators, backreferences and
  leftmost-longest from v1.2.0 — ADR 0013; any number of groups from
  v1.2.6 — ADR 0015; `[.a.]` and `[=a=]` from v1.3.0 — ADR 0016). Two
  matchers since 1.2.0: a
  single-pass Pike VM, and a step-limited backtracker over an explicit
  stack for patterns with a backreference.
- **`src/re2.cyr`** — RE2-flavor linear-time engine (M2, +named
  captures + inline flags from v0.7.0; +`\p{L}` + multi-byte
  literals + `(?i)` Unicode upgrade from v0.8.0; single-pass search and
  `RE2_FLAG_LONGEST` from v1.2.0; `RE2_FLAG_GNU_ANCHORS` from v1.2.6;
  characters past ASCII in brackets from v1.3.0).
  Pike NFA, codepoint-stepped matcher
  loop.
- **`src/pcre.cyr`** — PCRE-light backtracking engine (M3,
  +POSIX classes / inline flags / `\K` / branch-reset / conditional
  / callouts from v0.7.0; +`\p{L}` / `(?i)` Unicode / fixed-width
  lookbehind / recursion from v0.8.0; the matcher iterates over an
  explicit heap backtrack stack, with empty-iteration and recursion-loop
  rules, from v1.1.0 — ADR 0012; a group that can be asked for while it is
  open is set when it closes, from v1.3.0 — architecture note 006).
- **`src/fuzzy.cyr`** — Levenshtein edit-distance engine (M3.5,
  +Unicode NFD + exact-start recovery from v0.8.0; NFD on fixed buffers,
  byte-identical to stdlib `str_normalize`, from v1.2.1).
- **`src/vim.cyr`** — vim/cyim flavor engine (M4, +`\p{L}` +
  multi-byte literals + posix_classes refactor from v0.8.0; single-pass
  search from v1.2.1; vim's rules for very magic, anchors, braces, words
  past ASCII and brackets from v1.3.0 — ADR 0016). Pike NFA,
  codepoint-stepped matcher loop.

## Engines shipped

| Engine | Status | ABI prefix | Algorithm | Notes |
|---|---|---|---|---|
| **bre** | ✅ v1.2.0 (M1 + v0.7.0 catch-up + ADR 0013) | `niyama_bre_*` | Pike NFA; backtracker for backreference patterns | POSIX BRE (ADR 0002). v0.7.0 adds GNU `\<\>` boundaries + POSIX bracket classes (ADR 0007). v1.2.0: GNU operators, backreferences, leftmost-longest, single-pass search (ADR 0013). v1.2.6: more than nine groups, counts to 32,767 (ADR 0015). v1.3.0: collating symbols, a backslash in a bracket is a character (ADR 0016). |
| **re2** | ✅ v0.8.0 (M2 + M4.5 complete) | `niyama_re2_*` | Pike NFA, codepoint-stepped | ERE + linear-time guarantee at API (per ADR 0003). v0.7.0: named captures, inline flags, strict `^/$/.` defaults. v0.8.0: `\p{L}` Unicode props, multi-byte literal patterns, `(?i)` Unicode case-fold (ADR 0008). v1.2.0: single-pass search (the guarantee now holds for search too), `RE2_FLAG_LONGEST` (ADR 0013). v1.2.6: `RE2_FLAG_GNU_ANCHORS` (ADR 0015). v1.3.0: characters past ASCII in brackets, RE2's empty loops (ADR 0016). |
| **pcre** | ✅ v0.8.0 (M3 + M4.5 complete) | `niyama_pcre_*` | Backtracking | Perl-compat (per ADR 0004). Step-limit bound; explicit heap backtrack stack since v1.1.0 (ADR 0012). v0.7.0: POSIX classes, inline flags, `\K`, branch-reset, conditional, callouts. v0.8.0: `\p{L}`, `(?i)` Unicode, fixed-width lookbehind, recursion `(?R)` / `(?P>NAME)` (ADR 0008). v1.3.0: `\1` inside its group, `\1` under `(?i)` (ADR 0016). |
| **fuzzy** | ✅ v0.8.0 (M3.5 + M4.5 complete) | `niyama_fuzzy_*` | Levenshtein DP | Edit-distance, three match modes (per ADR 0005). v0.8.0: `FUZZY_FLAG_UNICODE_NFD`, exact start-position recovery via reverse-DP. |
| **vim** | ✅ v0.8.0 (M4 + M4.5 complete) | `niyama_vim_*` | Pike NFA, codepoint-stepped | vim/cyim flavor, 4 magicness modes (per ADR 0006). v0.8.0: `\p{L}` Unicode props, multi-byte literal patterns, POSIX-class code folded onto `src/posix_classes.cyr`. v1.2.1: single-pass search, codepoint-boundary seeds (ADR 0014). v1.3.0: vim's rules for very magic, anchors, braces, `\ze`, words and brackets past ASCII (ADR 0016). |

## Engine-selection guidance for consumers

| Want | Use |
|---|---|
| `grep -G` / `sed` POSIX BRE, GNU operators, backreferences, leftmost-longest extents | `bre` (check `BRE_E_STEP_LIMIT` when a backreference pattern is untrusted) |
| POSIX ERE leftmost-longest (`grep -E` extents) | `re2` with `niyama_re2_compile_opts(pat, RE2_FLAG_LONGEST)`; for GNU's `\<` `\>` too, `RE2_FLAG_LONGEST + RE2_FLAG_GNU_ANCHORS` (v1.2.6) |
| ERE + provable linear-time DoS-safety on untrusted input | `re2` |
| **Backref `\1`-`\9`** | `bre` for POSIX BRE syntax and leftmost-longest (v1.2.0, ADR 0013); `pcre` for Perl syntax and leftmost-first. vim refuses them (ADR 0009) |
| Lookahead, lookbehind, named captures, atomic groups, recursion | `pcre` |
| Both ERE features AND DoS-safety | `re2` (no backref/lookaround) |
| Both PCRE features AND bounded DoS-safety | `pcre` with `niyama_pcre_set_step_limit()` |
| Typo-tolerant matching, shell completion, fuzzy-name lookup | `fuzzy` |
| vim/cyim-flavor patterns (`\<`, `\>`, `\zs`/`\ze`, magicness) | `vim` |
| Unicode property classes `\p{L}` etc. | `re2`, `pcre`, or `vim` (v0.8.0+) |
| Case-insensitive / multi-line / dot-newline matching | `re2` or `pcre` with `(?i)`/`(?m)`/`(?s)` |
| Conditional or branch-reset patterns | `pcre` (`(?(...)...)`, `(?\|...)`) |
| Linear-time *family* (DoS-safe by construction) | `re2`, `vim`, and `bre` patterns without a backreference |
| Backtracking *family* (step-limit guarded) | `pcre`; `bre` patterns with a backreference |

### Known asymmetries / scope notes (v1.x)

Per ADR 0010 (Surface freeze) + the v0.9.0 review remainders:

- **`niyama_fuzzy_search_at` does not exist** (A1). bre/re2/pcre/vim
  all expose `_search_at(nfa, s, len, from)` for substring search
  from offset; fuzzy doesn't. Workaround: slice the input externally
  (`s + from` with appropriate `len - from`) and call
  `niyama_fuzzy_search`. Pinned for post-fold cyrius-stdlib
  extension.
- **Long Unicode property names not supported** (G3). niyama
  implements `\p{NAME}` with short names only — the 7 single-letter
  aggregates (`L M N P S Z C`) and 30 two-letter leaves (`Lu Ll Lt
  Lm Lo Mn ... Cn`). Long forms `\p{Letter}`, `\p{Uppercase_Letter}`
  not supported. Script properties `\p{Greek}`, `\p{Cyrillic}` not
  supported (different table, post-fold candidate). Block properties
  `\p{InGreek}` not supported.
- **Absolute anchors `\A` / `\z` / `\Z` not implemented** (G4); refused
  since 1.3.0 (`*_E_BAD_ESCAPE`), they were letters.
  niyama's `^` and `$` are strict-by-default in re2/pcre (per
  v0.7.0): `^` matches only at pos 0, `$` only at pos len, both
  unaffected by `\n` unless `(?m)` is set. This makes `^/$` (default)
  semantically equivalent to PCRE2's `\A`/`\z` for niyama purposes.
  Consumers porting PCRE2 patterns can substitute `\A` → `^` and
  `\z` → `$`. `\Z` (string-end-or-trailing-newline) has no exact
  equivalent; in practice `$\n?$` or `(?m)$` covers most uses.
- **`(?i)` is 1:1 fold only**, not full Unicode case folding. ß
  matches ß but not SS; İ matches İ but not i̇. Per ADR 0008 +
  v1.0 semantics-lock test (`tests/re2.tcyr` + `tests/pcre.tcyr`).
  Post-fold candidate.
- **`compile_opts` asymmetry**: fuzzy, vim and (since 1.2.0, for
  `RE2_FLAG_LONGEST`; 1.2.6 added `RE2_FLAG_GNU_ANCHORS`) re2 expose a `_compile_opts` entry point; bre and
  pcre have only `_compile`. bre needs none: its GNU operators and
  leftmost-longest are always on.
- **Group extents are not POSIX's subexpression rule** (bre; re2 under
  `RE2_FLAG_LONGEST`). Among equal-length matches the reported groups are
  the first in priority order. The backreference matcher lets an extra
  empty iteration match empty (XBD 9.3.6 forbids it), which can change an
  extent for a backreference to a group repeated with a nullable body.
  Roadmap § Maintenance; ADR 0013 § Consequences.
- **bre's backreference budget is per call** (ADR 0013), shared by every
  start offset. A linear-time pattern can run out on a very long subject:
  `\([0-9]\)\1` over 400,000 `a` + `77` answers -1 with `BRE_E_STEP_LIMIT`.
  It fails closed and says so; raise it with `niyama_bre_set_step_limit`.
- **re2 without `RE2_FLAG_GNU_ANCHORS` reads `\<` as `<`**, with no error,
  as RE2 does. A consumer that takes GNU's ERE has to pass the flag.
- **bre refuses `\d` and every other letter that is no escape of its own**
  (v1.3.0), where GNU grep reads the letter and warns. A consumer that wants
  that drops the backslash itself when it gets `BRE_E_BAD_ESCAPE`.
- **What vim, RE2 and PCRE2 answer differently still** is in the roadmap,
  § Candidates.
- **A bre group past the ninth is not reported** (v1.2.6): `group_start`
  answers -1 for it, as for a group that did not take part.

## Fold-ready artifact

- `dist/niyama.deps` — sidecar emitted by `cyrius distlib` from 6.6.0
  (v1.0.8) for downstream `cyrius deps`, checked in alongside the bundle.
  Since v1.0.13 (cyrius 6.6.18) it lists only the leaves the
  compile-verify proves the bundle needs: 4 (`unicode alloc string str`)
  through 1.2.0, 3 (`alloc string unicode`) at 1.2.1, when fuzzy
  stopped calling `str_*`, and 4 again since 1.2.2, with `mmap`. It listed all 9 declared leaves before.
- **Requires block (v1.0.13).** The bundle opens with a compile-verified
  `include "lib/…"` per sidecar leaf, so `include "dist/niyama.cyr"` alone
  compiles. `tests/niyama_raw_include.tcyr` pins it; CI builds that file
  with `cyrius build --no-deps`, since `cyrius test` auto-prepends
  `[deps] stdlib` and would pass without the block.
- `dist/niyama.cyr` — single-include bundle. v1.0.10 prepends
  `src/nfa_edit.cyr` ahead of the two other shared modules; consumers are
  unaffected because the bundle is still one file and `dist/niyama.deps`
  is unchanged. v0.8.0 prepends both
  shared modules (`src/posix_classes.cyr` then `src/unicode_props.cyr`)
  ahead of the five engine modules. Consumers also need stdlib
  `lib/unicode/{categories,casefold,normalize}.cyr` (and, through 1.2.0,
  `lib/str.cyr`).
  ADR 0010 locks its public symbol set.
- **Fold copy.** cyrius 6.8.8 vendors niyama **1.3.0** as
  `lib/niyama.cyr`. 1.3.1 reaches it on cyrius's next refold from the tag.
  cyrius's folds-parity gate compiles the fold for agnos.

## Tests

- `tests/niyama_raw_include.tcyr` — raw-include check of the bundle (3
  assertions, v1.0.13).
- **`tests/flavor_rules.tcyr`** — 406 assertions (v1.3.0): the rules of each
  flavor (ADR 0016 § 5). A row is a pattern, a subject and the whole answer, the
  match and every group, as the flavor's own tool gives it. A few rows are
  niyama's own by design; they say so.
- `tests/niyama.tcyr` — **cross-engine invariants** (365 assertions,
  v1.3.0: +325 — groups after a miss, the escapes of each engine and mode,
  brackets, ranges, counts; it was a 2-assertion scaffold). Pins the assumptions no single-engine suite
  can see: every engine's `OP_JMP`/`OP_SPLIT` must equal `NFA_OP_JMP`/
  `NFA_OP_SPLIT` (the shared relocation code identifies branches by those
  numbers, so renumbering an engine would silently emit a corrupt program),
  and since 1.2.1 the Pike engines' CHAR / SAVE (the literal analysis),
  `MAX_CLASSES == 64` everywhere, and the shared escape decoder and
  blob-edit paths behaving identically across engines.
- **`tests/bre.tcyr`** — 327 BRE assertions (v1.0.9: +11; v1.2.0: +148 —
  GNU operators, context rules, alternation, leftmost-longest,
  backreferences and their step limit, the single-pass search; v1.2.1:
  +21 — allocation exhaustion, hardening, required literals; v1.2.4: +7;
  v1.2.6: +28 — groups past the ninth, nesting, counts, `x\{0\}*`, the charge
  of a compare, the skip past anchors).
- **`tests/re2.tcyr`** — 290 RE2 assertions (v1.0.9: +24; v1.2.0: +39 —
  `RE2_FLAG_LONGEST`, the single-pass search, codepoint-boundary seeds;
  v1.2.1: +25; v1.2.4: +2; v1.2.6: +25 — `RE2_FLAG_GNU_ANCHORS`).
- **`tests/pcre.tcyr`** — 374 PCRE assertions (v1.0.9: +19; v1.1.0:
  +68 — long subjects, empty iterations, recursion loops, the stack
  ceiling, no per-call allocation; v1.2.1: +16; v1.2.4: +58 — loop slots,
  nested conditionals, calls into counted and `{0}` groups, open-group
  backreferences, the step budget; v1.2.6: +5 — the charge of a compare;
  v1.3.0: +2).
- **`tests/fuzzy.tcyr`** — 83 fuzzy assertions (v1.0.9: +13; v1.2.1: +11;
  v1.2.4: +2).
- **`tests/vim.tcyr`** — 171 vim assertions (v1.0.9: +13; v1.2.1: +47 —
  the single-pass search, `\zs` origins, compile errors, hardening;
  v1.2.4: +2).
- **`tests/survives_alloc_reset.tcyr`** — 26 assertions (v1.2.2; v1.2.4:
  +12): every engine's scratch outlives `alloc_reset()`, a refused init's
  included. Its pcre recursion rows can only fail on cx or agnos.
- **`tests/strict_utf8.tcyr`** — 43 assertions (v1.2.3): overlong forms,
  surrogates, values past U+10FFFF and characters cut short, in every
  engine, and in a pattern.
- **`tests/literal_search.tcyr`** — 43 assertions (v1.2.5): the search for a
  pattern's literals reads its subject and no more (each subject ends where
  its page does, and the next page cannot be read), agrees with a plain loop
  on random literals, and picks the byte and keeps the literals it should; a
  pattern can be compiled before the engines' globals are set. On cx, agnos
  and Windows the row for the unreadable page is skipped by name: there is no
  such page. Elsewhere it fails without one.
- **`tests/{bre,re2,pcre,fuzzy,vim}.bcyr`** — per-engine bench harnesses.
- `tests/niyama.bcyr` — scaffold smoke bench (1 row). Repaired at
  v1.0.8; it had never compiled, calling a `bench()` entry point
  stdlib does not expose. 6 runnable bench harnesses total.
- **`fuzz/{bre,re2,pcre,fuzzy,vim}.fcyr`** — per-engine fuzz harnesses.

Aggregate: `cyrius test` reports **12 files (11 `.tcyr` plus the
`[build].test` entry), 2,131 assertions**, all passing on x86_64, plain and
optimized, and on aarch64 and riscv64 under qemu (v1.3.1; v1.2.5's 1,340
passed on aarch64, riscv64, macOS and Windows hardware too). The history is 661
at v1.0.8 → 741 at v1.0.9 (the P(-1) regression coverage) → 773 at
v1.0.10 (the cross-engine invariant suite) → 776 at v1.0.13
(`tests/niyama_raw_include.tcyr`) → 844 at v1.1.0 (the pcre backtrack
stack) → 1,031 at v1.2.0 (ADR 0013) → 1,157 at v1.2.1 (the P(-1) sweep)
→ 1,171 at v1.2.2 → 1,214 at v1.2.3 → 1,297 at v1.2.4 → 1,340 at v1.2.5
→ 1,398 at v1.2.6 → 2,131 at v1.3.0.

**Correction (v1.0.12):** v1.0.9 and v1.0.10 recorded 747 and 779. The
per-file counts above were right; the aggregates also added the
`6 passed, 0 failed` line that `cyrius test` prints last, which counts
files, not assertions. When totalling, sum only the lines ending
`(N total)`.

`cyrius fuzz` runs 6 files, all passing: the 5 per-engine harnesses
(**1729 assertions**; 1689 from v0.9.0 to v1.0.13, +26 long-subject pcre
cases at v1.1.0, +8 at v1.2.0, +4 at v1.2.1, +2 at v1.2.4) plus the zero-assertion
`tests/niyama.fcyr` scaffold. CI gates on it since v1.1.0, and since v1.3.1 on
the optimized build of both too. Since v1.2.0 the
bre and re2 harnesses each run a 600-case differential (the single pass
against a per-offset run; bre's Pike VM against its backtracker; re2's two
modes), and since v1.2.1 vim does too (all four modes) and fuzzy checks its
NFD against stdlib `str_normalize`. Since v1.2.4 pcre checks 3,000 random
well-formed nested patterns for ordered spans, an honest step count and a
stable start; since v1.3.0 one in four is under `(?i)`, and re2's and vim's
patterns have brackets with characters past ASCII and loops on nothing. They assert only on a mismatch, so they add coverage, not
assertions.

Bench history captured in [`../benchmarks.md`](../benchmarks.md).
Security audit history in [`../audit/`](../audit/).
Architecture invariants in [`../architecture/`](../architecture/).

## Dependencies

Direct (declared in `cyrius.cyml`):

- stdlib — string, fmt, alloc, io, vec, str, syscalls, assert, unicode, mmap
  (v1.2.2).
  (`unicode` added post-v0.7.0 alongside the toolchain bump per ADR
  0008 — pulls in the `lib/unicode/{categories,casefold,normalize,
  _decode}.cyr` tree.)

`cyrius deps` vendors those 10 leaves as 39 files including transitive
includes. Since v1.0.12 each is locked by sha256 in `cyrius.lock`, stamped
with the pin, and CI checks it with `cyrius deps --verify`. niyama has no
git `[deps.*]` entries, so `cyrius update` has nothing to move.

## Consumers

| Consumer | Status | Notes |
|----------|--------|-------|
| kriya | Active (via the cyrius fold) | coreutils-equivalent. `grep` (bre, re2 for `-E`), `find -regex` and `nl -b p` compile through `niyama_bre` / `niyama_re2`. Filed the five 2026-11-03 issues that 1.2.0 repairs; it was missing from this table until then. Its workarounds (`icase_bre_literal_stars`, `nl`'s GNU-escape refusal, the literal byte scanner) can go once its cyrius carries 1.2.0. Filed three more on 2026-12-24, repaired in 1.2.6: with the cyrius that carries it, `grep -E` passes `RE2_FLAG_GNU_ANCHORS`, and a pattern of ten groups needs no second engine. |
| [cyim](https://github.com/MacCracken/cyim) | Active (consumer #1) | Includes cyrius stdlib's folded `lib/niyama.cyr` (cyim 1.10.x). `--regex=<flavor>` covers all five flavors; per cyim ADR 0002, cyim needs no code changes. |
| AGNOS kernel | Consumer #2 per ADR 0011 | Long-horizon pin, queued for the bare-metal target. No `niyama_*` references in `agnos/src` as of 2026-09-23. |
| owl | Planned | Pager / cat-class utility. No `niyama_*` references in `src/` as of 2026-09-23. |
| agnoshi | Planned | AI shell — `fuzzy` for shell completion. No `niyama_*` references in `src/` as of 2026-09-23. |
| daimon | Planned | Agent orchestration — `re2` for DoS-safe pattern gates, `pcre` with a step limit for richer patterns, `fuzzy` for fuzzy-name match. No `niyama_*` references in `src/` as of 2026-09-23. |

## Next

niyama-the-repo is in fold-maintenance. The fold triggered on 2026-05-06
at cyrius v5.9.0 (ADR 0011). Going forward:

1. **v1.x patches** — bug fixes, hardening and toolchain pin bumps; no
   surface changes (ADR 0010; 1.2.6 is an exception, ADR 0015). Each tag reaches cyrius stdlib's
   `lib/niyama.cyr` on its next refold.
2. **v1.x minors** — additive surface or changed answers a consumer needs,
   each with an ADR (1.1.0: ADR 0012; 1.2.0: ADR 0013; 1.3.0: ADR 0016);
   cyrius re-vendors from the tag the same way.
3. **Post-fold extensions** — additive-only, with no niyama-side
   consumer. The pinned candidates are vim backref (ADR 0009), fuzzy
   `_search_at`, long Unicode property names and full `(?i)` case
   folding.
4. **niyama v2.0** — speculative, only if a need exceeds the additive-only
   model. It would be a new namespace; v1.x consumers are unaffected.

See [`roadmap.md`](roadmap.md) for the open work (forward-looking only;
shipped history is the CHANGELOG), [ADR 0010](../adr/0010-surface-freeze.md)
for the freeze contract, and
[ADR 0011](../adr/0011-fold-readiness-and-trigger.md) for the fold record.
