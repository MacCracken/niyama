# niyama — Benchmark history

Per-engine benchmark numbers captured at each major release as the
regression-detection floor for the next release. P(-1) step 2 (CLAUDE.md
§ Process) sets this baseline; step 7 (post-review) re-runs against it.

Re-run any single engine with `cyrius bench tests/<engine>.bcyr`.

## Conventions

- All measurements via `cyrius bench` — wall-clock per-iteration averages
  with min/max captured. iter-count is per-bench (10k–100k typical).
- Numbers are wall-clock on a single x86_64 development machine; not
  comparison-grade across hosts. The use is *regression detection
  within niyama*, not "niyama vs PCRE2 the C library."
- A regression = a row's `avg` increasing by more than ~20% (single-host
  noise margin) without a known cause. Smaller drift is logged but not
  acted on.

## v0.8.0 baseline (P(-1) step 2 — pre-hardening)

**Date**: 2026-05-05
**Cyrius**: 5.8.65
**Host**: Linux 7.0.3-arch1-1 x86_64

### bre

| Bench | avg | min | max | iters |
|---|---|---|---|---|
| `bre_compile_literal` | 2µs | 1µs | 205µs | 10 000 |
| `bre_compile_dot_star` | 2µs | 1µs | 96µs | 10 000 |
| `bre_compile_quantifier` | 2µs | 1µs | 96µs | 10 000 |
| `bre_compile_group` | 2µs | 1µs | 56µs | 10 000 |
| `bre_search_literal_hit` | 40µs | 35µs | 131µs | 10 000 |
| `bre_search_literal_miss` | 7µs | 5µs | 87µs | 10 000 |
| `bre_search_dot_star` | 102µs | 99µs | 155µs | 1 000 |
| `bre_search_class` | 1µs | 1µs | 57µs | 1 000 |
| `bre_search_quantifier` | 2µs | 2µs | 59µs | 10 000 |
| `bre_search_anchored` | 1µs | 1µs | 72µs | 100 000 |
| `bre_search_group` | 15µs | 13µs | 72µs | 1 000 |

### re2

| Bench | avg | min | max | iters |
|---|---|---|---|---|
| `re2_compile_literal` | 3µs | 2µs | 26µs | 10 000 |
| `re2_compile_alt` | 3µs | 3µs | 54µs | 10 000 |
| `re2_compile_email` | 4µs | 3µs | 16µs | 10 000 |
| `re2_search_literal` | 41µs | 35µs | 415µs | 10 000 |
| `re2_search_alt` | 71µs | 64µs | 274µs | 10 000 |
| `re2_search_class` | 148µs | 141µs | 216µs | 1 000 |
| `re2_search_email` | 14µs | 13µs | 58µs | 10 000 |

### pcre

| Bench | avg | min | max | iters |
|---|---|---|---|---|
| `pcre_compile_literal` | 3µs | 2µs | 114µs | 10 000 |
| `pcre_compile_email` | 4µs | 3µs | 588µs | 10 000 |
| `pcre_compile_backref` | 4µs | 2µs | 160µs | 10 000 |
| `pcre_compile_lookahead` | 3µs | 2µs | 93µs | 10 000 |
| `pcre_search_literal` | 17µs | 14µs | 104µs | 10 000 |
| `pcre_search_alt` | 61µs | 56µs | 131µs | 10 000 |
| `pcre_search_email` | 8µs | 6µs | 85µs | 10 000 |

### fuzzy

| Bench | avg | min | max | iters |
|---|---|---|---|---|
| `fuzzy_compile_default` | 971ns | 811ns | 202µs | 100 000 |
| `fuzzy_compile_opts` | 959ns | 811ns | 122µs | 100 000 |
| `fuzzy_distance_short` | 806ns | 761ns | 24µs | 100 000 |
| `fuzzy_distance_long` | 2µs | 2µs | 21µs | 100 000 |
| `fuzzy_match` | 794ns | 762ns | 6µs | 100 000 |
| `fuzzy_search_short` | 2µs | 2µs | 23µs | 100 000 |
| `fuzzy_search_long_256B` | 26µs | 25µs | 58µs | 10 000 |
| `fuzzy_search_prefix` | 1µs | 1µs | 35µs | 100 000 |
| `fuzzy_medium_pattern_distance` | 14µs | 14µs | 38µs | 10 000 |

### vim

| Bench | avg | min | max | iters |
|---|---|---|---|---|
| `vim_compile_magic` | 2µs | 1µs | 31µs | 10 000 |
| `vim_compile_very_magic` | 2µs | 1µs | 82µs | 10 000 |
| `vim_compile_nomagic` | 2µs | 1µs | 100µs | 10 000 |
| `vim_compile_very_nomagic` | 2µs | 841ns | 202µs | 10 000 |
| `vim_compile_zs_ze` | 2µs | 1µs | 75µs | 10 000 |
| `vim_compile_posix` | 3µs | 2µs | 105µs | 10 000 |
| `vim_search_magic` | 6µs | 5µs | 90µs | 10 000 |
| `vim_search_very_magic` | 6µs | 5µs | 88µs | 10 000 |
| `vim_search_nomagic` | 6µs | 5µs | 64µs | 10 000 |
| `vim_search_very_nomagic` | 6µs | 5µs | 71µs | 10 000 |
| `vim_search_zs_ze` | 2µs | 1µs | 26µs | 10 000 |
| `vim_search_posix` | 2µs | 2µs | 19µs | 10 000 |
| `vim_search_word_bound` | 2µs | 1µs | 56µs | 10 000 |

## Cross-engine observations (from this baseline)

A few rows worth flagging for the step 3 internal review:

- **`re2_search_class` at 148µs** is the highest per-iteration cost in
  the entire matrix — ~37× `re2_compile_email`. The benchmark's input
  is intentionally character-class-heavy; check whether the Pike NFA's
  per-byte class-lookup loop has a hot inner that could be tightened.
- **`bre_search_dot_star` at 102µs** is the second-highest, which is
  consistent with `.*` being the worst-case Pike NFA pattern (every
  position must be tried). Less actionable but worth a glance for any
  byte-stepped redundancy.
- **`bre_search_literal_hit` at 40µs vs `bre_search_literal_miss` at
  7µs** — 5.7× gap. Hits do extra work to record match position; the
  miss path bails fast. Expected. No action.
- **`re2_search_literal` at 41µs vs `pcre_search_literal` at 17µs** —
  pcre is 2.4× faster on literal search than re2. pcre uses
  byte-stepped backtracking with a fast-bail path; re2 uses
  codepoint-stepped Pike NFA threads with full thread queueing.
  Architectural difference, expected. Documenting so it doesn't
  read as a re2 regression in step 7.
- **fuzzy compile is sub-microsecond** — fastest engine to compile, by
  10–20× over the regex engines. Expected (no opcode emission, just
  a memcpy into the handle).

These don't move v0.8.0 → v0.9.0. They're seeds for the deep review +
optimization opportunities in step 3.

## v0.9.0 post-hardening (P(-1) step 7 — diff vs. v0.8.0)

**Date**: 2026-05-05 (same-day rerun)
**Cyrius**: 5.8.65 (unchanged)
**Host**: Linux 7.0.3-arch1-1 x86_64 (unchanged)

Step 6 work landed: G2 (re2 POSIX bracket classes), C1 (boundary
tests across 4 engines), C3 (invalid-UTF-8 fuzz seeds across 3
fuzz harnesses), F1 (4 architecture notes). No matcher-loop or
opcode changes. Expected: zero regression.

### Diff summary (all rows; > 5% change is the action threshold)

All 47 measurements within **±2.5%** of the v0.8.0 baseline.
Treating as **noise** (single-host wall-clock, run-to-run
variance is in this range).

Notable rows:

- `re2_search_class`: 148µs → 147µs (−0.7%). The bench harness's
  re2 class search hits the same byte-bitmap path post-G2; POSIX
  class additions are inside the parser, not the matcher.
- `bre_search_literal_hit`: 40µs → 41µs (+2.5%). Within run noise.
- `fuzzy_compile_default`: 971ns → 984ns (+1.3%). Within run noise.

No bench moved more than 2.5% in either direction. Conclusion:
**no regressions from v0.9.0 step-6 work.**

### B4 finding (pcre in-loop saves alloc) — gated decision

The v0.9.0 review flagged `pcre.cyr` allocating
`PCRE_MAX_SAVES * 8` bytes (160 bytes) inside `_pcre_match_run` at
6 sites (SPLIT, LOOKAHEAD, NLOOKAHEAD, LOOKBEHIND, RECURSE, plus
top-level entry) as a possible perf concern for long-running
consumers. Step-7 measurement gates the refactor.

**Result**: no measurable impact at the v0.8.0 bench corpus level
(pcre rows all within noise). The benchmarks don't deeply nest
LOOKAHEAD / RECURSE patterns; allocation cost is invisible at
this workload.

**Decision**: **defer to post-fold.** Per ADR 0009 + 004
(architecture/004-no-shared-matcher-kernel.md), per-engine
optimizations are isolated and don't affect the v1.0 ABI freeze.
A future cyim-style consumer hitting deeply-nested patterns can
motivate the refactor with a real bench. Adding it speculatively
near freeze trades risk for unmeasured benefit.

The audit note (`docs/audit/2026-05-05-audit.md` § 2 Buffer safety)
documents B4 with this status.

### Going forward

v1.0 closeout will re-run benches once more as the final regression
gate. If any row moves > 5% between v0.9.0 step-7 and v1.0 closeout
without a known cause, that's a step-9 redo.

## v1.0.7 pin bump (6.4.64 → 6.5.29 — same-day A/B)

**Date**: 2026-08-19
**Cyrius**: 6.4.64 (old pin) vs 6.5.29 (new pin)
**Host**: Linux 7.1.8-arch1-3 x86_64

### Method

Unlike the v0.8.0 / v0.9.0 rows above, this is a **same-day A/B on one
host**, not a comparison against a stored baseline. Both toolchains built
the identical working tree with the identical vendored `lib/`, so the only
variable is the compiler. This matters because the numbers here are *not*
comparable to the v0.8.0 / v0.9.0 tables: `cyrius bench` now measures and
subtracts a per-sample timer floor (~1.34µs per clock read), which the
earlier baselines did not do. Both pins report that floor, so old-vs-new
below is like-for-like even though old-vs-v0.9.0 is not.

Each pin was run **3×** over all 5 harnesses; the table compares per-row
**medians**, with each row's own run-to-run spread shown so noise is
visible rather than inferred. A single run of each had suggested 14 rows
over the ±5% action threshold — all 14 collapsed into the noise band once
repeated, which is the reason the 3× protocol is recorded here.

### Result

**No regression.** Aggregate drift across all 57 measurements:
mean **+0.04%**, median **+0.20%**.
**Zero rows** exceed ±5% by more than their own run-to-run spread. The only
row nominally over threshold is `bre_search_class` (+7.0%), whose old-side
spread is 8.3% — noise.

| Bench | 6.4.64 (median) | 6.5.29 (median) | Δ | spread old / new |
|---|---|---|---|---|
| `bre_compile_literal` | 4.803µs | 4.671µs | -2.7% | 4.0% / 2.2% |
| `bre_compile_dot_star` | 4.859µs | 4.776µs | -1.7% | 2.2% / 0.9% |
| `bre_compile_quantifier` | 4.912µs | 4.775µs | -2.8% | 3.7% / 1.2% |
| `bre_compile_group` | 4.759µs | 4.695µs | -1.3% | 1.7% / 0.6% |
| `bre_search_literal_hit` | 32.638µs | 32.729µs | +0.3% | 0.4% / 0.9% |
| `bre_search_literal_miss` | 5.802µs | 5.847µs | +0.8% | 1.5% / 0.2% |
| `bre_search_dot_star` | 109.610µs | 110.382µs | +0.7% | 7.0% / 3.6% |
| `bre_search_class` | 1.406µs | 1.505µs | +7.0% | 8.3% / 0.5% |
| `bre_search_quantifier` | 2.180µs | 2.195µs | +0.7% | 2.4% / 1.7% |
| `bre_search_anchored` | 1.255µs | 1.275µs | +1.6% | 1.5% / 1.9% |
| `bre_search_group` | 15.192µs | 15.199µs | +0.0% | 1.2% / 2.2% |
| `re2_compile_literal` | 5.367µs | 5.393µs | +0.5% | 9.5% / 3.4% |
| `re2_compile_alt` | 5.907µs | 5.902µs | -0.1% | 7.0% / 0.7% |
| `re2_compile_email` | 6.256µs | 6.319µs | +1.0% | 6.9% / 3.2% |
| `re2_search_literal` | 32.865µs | 32.577µs | -0.9% | 3.3% / 2.6% |
| `re2_search_alt` | 62.472µs | 63.345µs | +1.4% | 2.6% / 1.6% |
| `re2_search_class` | 141.947µs | 141.979µs | +0.0% | 1.8% / 1.1% |
| `re2_search_email` | 13.660µs | 13.593µs | -0.5% | 2.2% / 3.2% |
| `re2_dos_alt_explosion (200a)` | 83.986µs | 86.291µs | +2.7% | 2.6% / 2.5% |
| `re2_dos_nested_star (200a)` | 59.148µs | 60.632µs | +2.5% | 2.5% / 4.4% |
| `re2_dos_optional_chain (30a)` | 207.328µs | 205.191µs | -1.0% | 1.2% / 1.5% |
| `pcre_compile_literal` | 5.345µs | 5.360µs | +0.3% | 2.6% / 2.0% |
| `pcre_compile_email` | 6.260µs | 6.173µs | -1.4% | 3.4% / 3.4% |
| `pcre_compile_backref` | 5.702µs | 5.723µs | +0.4% | 3.3% / 4.0% |
| `pcre_compile_lookahead` | 5.397µs | 5.383µs | -0.3% | 3.3% / 0.4% |
| `pcre_search_literal` | 12.019µs | 12.022µs | +0.0% | 1.1% / 2.6% |
| `pcre_search_alt` | 44.806µs | 45.072µs | +0.6% | 2.7% / 1.4% |
| `pcre_search_email` | 5.902µs | 5.929µs | +0.5% | 0.6% / 0.5% |
| `pcre_backref` | 770ns | 776ns | +0.8% | 1.9% / 3.1% |
| `pcre_lookahead` | 133.646µs | 134.052µs | +0.3% | 1.7% / 1.5% |
| `pcre_neg_lookahead` | 849ns | 865ns | +1.9% | 1.6% / 1.2% |
| `pcre_atomic` | 1.539µs | 1.559µs | +1.3% | 3.3% / 1.7% |
| `pcre_named_captures` | 1.773µs | 1.728µs | -2.5% | 1.6% / 1.6% |
| `pcre_dos_bounded (step_limit=50k)` | 1.956ms | 1.973ms | +0.9% | 1.8% / 1.0% |
| `fuzzy_compile_default` | 534ns | 528ns | -1.1% | 1.3% / 0.6% |
| `fuzzy_compile_opts` | 512ns | 513ns | +0.2% | 2.5% / 2.1% |
| `fuzzy_distance_short` | 461ns | 455ns | -1.3% | 2.6% / 1.1% |
| `fuzzy_distance_long` | 2.420µs | 2.443µs | +1.0% | 3.1% / 0.1% |
| `fuzzy_match` | 462ns | 459ns | -0.6% | 2.8% / 0.4% |
| `fuzzy_search_short` | 2.683µs | 2.690µs | +0.3% | 4.6% / 2.2% |
| `fuzzy_search_long_256B` | 27.521µs | 27.651µs | +0.5% | 0.2% / 11.0% |
| `fuzzy_search_prefix` | 1.524µs | 1.557µs | +2.2% | 4.9% / 2.2% |
| `fuzzy_case_insensitive` | 583ns | 590ns | +1.2% | 0.5% / 1.7% |
| `fuzzy_medium_pattern_distance` | 14.999µs | 15.070µs | +0.5% | 1.1% / 1.7% |
| `vim_compile_magic` | 4.849µs | 4.883µs | +0.7% | 5.4% / 2.2% |
| `vim_compile_very_magic` | 4.827µs | 4.783µs | -0.9% | 0.0% / 5.5% |
| `vim_compile_nomagic` | 4.888µs | 4.774µs | -2.3% | 3.0% / 2.7% |
| `vim_compile_very_nomagic` | 4.918µs | 4.844µs | -1.5% | 3.4% / 1.6% |
| `vim_compile_zs_ze` | 5.042µs | 5.050µs | +0.2% | 0.4% / 1.4% |
| `vim_compile_posix` | 5.077µs | 5.074µs | -0.1% | 1.8% / 0.9% |
| `vim_search_magic` | 5.321µs | 5.352µs | +0.6% | 1.5% / 1.4% |
| `vim_search_very_magic` | 5.409µs | 5.334µs | -1.4% | 2.9% / 2.8% |
| `vim_search_nomagic` | 5.354µs | 5.270µs | -1.6% | 1.3% / 2.5% |
| `vim_search_very_nomagic` | 5.361µs | 5.320µs | -0.8% | 1.5% / 4.0% |
| `vim_search_zs_ze` | 1.731µs | 1.691µs | -2.3% | 2.7% / 1.5% |
| `vim_search_posix` | 1.981µs | 1.957µs | -1.2% | 3.6% / 2.7% |
| `vim_search_word_bound` | 1.963µs | 1.945µs | -0.9% | 2.5% / 10.1% |

### Note — binary size, not speed

The pin bump also changed **binary size**, which these timings do not
capture: the DCE'd smoke binary grew 4,544 B → 401,240 B. That is a fix
rather than a regression — cyrius ≤ 6.5.15 silently ignored
`[deps] stdlib` auto-include, so the old binary simply had no stdlib
linked into it. Runtime performance is unaffected, which is what the
table above establishes. See CHANGELOG § 1.0.7 and
`development/state.md` § Toolchain.

## v1.0.9 P(-1) hardening (steps 2 and 7 — baseline vs. post-review)

**Date**: 2026-09-08
**Cyrius**: 6.6.0
**Host**: Linux 7.2.3-arch1-3 x86_64
**Method**: 3 runs per harness, per-row medians, measured timer floor
subtracted per sample. 53 rows across the 5 per-engine harnesses.

### Result — no regressions; broad, large improvements

| | value |
|---|---|
| Rows compared | 53 |
| Rows regressed beyond +5% | **0** |
| Rows improved beyond −5% | 38 |
| Drift mean | **−14.29%** |
| Drift median | **−15.48%** |
| Best row | `fuzzy_medium_pattern_distance` **−33.3%** |
| Worst row | `bre_compile_literal` +0.5% (inside its 1.5% spread) |

### Controlled confirmation

The step-2 baseline was taken hours before step 7, and this host drifts
over a session, so the sequential comparison was re-run as an
**interleaved A/B** — v1.0.8 source vs. v1.0.9 source, same toolchain,
alternating runs, 3 rounds each:

| Row | v1.0.8 | v1.0.9 | drift |
|---|---|---|---|
| `re2_search_literal` | 25.242µs | 21.230µs | **−15.9%** |
| `re2_search_alt` | 49.932µs | 45.649µs | **−8.6%** |
| `re2_search_class` | 122.205µs | 115.328µs | **−5.6%** |
| `re2_search_email` | 11.739µs | 10.893µs | **−7.2%** |
| `fuzzy_distance_long` | 2.257µs | 1.689µs | **−25.2%** |
| `fuzzy_search_long_256B` | 25.569µs | 19.200µs | **−24.9%** |
| `fuzzy_search_prefix` | 1.414µs | 1.071µs | **−24.3%** |
| `fuzzy_medium_pattern_distance` | 13.990µs | 10.272µs | **−26.6%** |
| `re2_compile_*` (3 rows) | — | — | +1.8% .. −0.3% |
| `fuzzy_compile_*` (2 rows) | — | — | −0.5% .. −0.2% |

Mean −12.81%, median −15.74%. Compile rows are neutral and search rows
improve, which is exactly where the changes are.

### Why the security fixes made it faster

The wins are a **side effect of the C2 leak repairs**, not of separate
optimization work:

- `_<engine>_pike_run` called `alloc()` **twice per start position** of
  every search. `alloc()` takes a lock (`_alloc_lock_acquire`), so an
  unanchored search over N bytes performed 2N locked allocations. Hoisting
  that scratch to process lifetime removed them from the hot loop —
  that is the 5–25% on every `*_search_*` row across bre/re2/pcre/vim.
- `fuzzy`'s larger 15–27% adds two more: `_fuzzy_fold` was called
  `plen × slen` times to recompute a value depending only on the column
  (now prefolded once per call, `_fuzzy_prefold`), and
  `niyama_fuzzy_search` allocated an 8-byte out-param on every call.

### Measured and rejected

One optimization was implemented, measured and **discarded**: guarding the
per-thread save copy with the `_m_lastgen` dedup check before staging it
(16 call sites across bre/re2/vim). The hypothesis was that the copy is
wasted whenever the thread is deduped. Interleaved A/B over 31 rows:
mean −0.29%, median −0.12%, every row inside its own noise band. The dedup
rarely fires at those sites, so the guard only adds a branch. Reverted per
CLAUDE.md § Refactoring Policy — no speculative changes to a hot matcher
loop without measured benefit.


## v1.0.12 pin bump (6.6.2 → 6.6.6 — same-boot interleaved A/B)

**Date**: 2026-09-23
**Cyrius**: 6.6.2 (old pin) vs 6.6.6 (new pin)
**Host**: Linux 7.2.6-arch2-1 x86_64, clocksource `hpet`

### Method

Each side is the **complete state its pin produces**, not just a compiler
swap. Unlike the v1.0.7 A/B, the vendored `lib/` differs too. A = 6.6.2
`cycc` + the 6.6.2 stdlib snapshot, B = 6.6.6 `cycc` + the 6.6.6
snapshot, both building the same working tree in two scratch copies. The
pin genuinely selects the compiler: `cyrius build -v` under the 6.6.2 pin
reports `~/.cyrius/versions/6.6.2/bin/cycc`.

Five interleaved rounds were run over all 6 harnesses, and the side that
went first alternated each round to cancel time-ordered drift. The table
compares per-row **medians of `avg`**. Spread is each side's
`(max − min) / median` over its 5 runs. Every run measured a timer floor
of 1.32–1.42 µs, on both sides.

`avg` is the only column compared, because 6.6.5 rewrote `lib/bench.cyr`'s
`min` / `max`. A window must now clear a resolution bar before it can
claim an extreme; an unresolved one prints the mean. Those two columns
are therefore not comparable across this bump. 6.6.5 also switched the
ns rounding to half-up, which removes a small upward bias in `avg`. That
is negligible at the µs scale of these rows, and the one sub-10 ns row
(`niyama_noop`) reads 3 ns on both sides.

### Result

**No regression.** 57 per-engine rows plus the 1-row smoke harness:
mean **−0.16%**, median **−0.13%**, range **−4.0% .. +3.4%**. **Zero rows**
move beyond ±5%. The per-engine harnesses have not changed since v1.0.7,
whose A/B also compared 57 rows; the v1.0.8 – v1.0.10 entries quote 53.

| Bench | 6.6.2 (median) | 6.6.6 (median) | Δ | spread old / new |
|---|---|---|---|---|
| `bre_compile_literal` | 2.058µs | 2.011µs | -2.3% | 7.3% / 12.2% |
| `bre_compile_dot_star` | 2.182µs | 2.201µs | +0.9% | 14.9% / 9.0% |
| `bre_compile_quantifier` | 2.283µs | 2.333µs | +2.2% | 6.1% / 9.4% |
| `bre_compile_group` | 2.169µs | 2.157µs | -0.6% | 6.8% / 9.6% |
| `bre_search_literal_hit` | 23.197µs | 22.993µs | -0.9% | 5.9% / 2.6% |
| `bre_search_literal_miss` | 4.111µs | 4.115µs | +0.1% | 4.3% / 2.1% |
| `bre_search_dot_star` | 101.251µs | 99.955µs | -1.3% | 6.8% / 3.4% |
| `bre_search_class` | 1.367µs | 1.328µs | -2.9% | 8.4% / 1.9% |
| `bre_search_quantifier` | 1.820µs | 1.777µs | -2.4% | 6.7% / 1.9% |
| `bre_search_anchored` | 1.155µs | 1.138µs | -1.5% | 5.3% / 3.1% |
| `bre_search_group` | 13.745µs | 13.443µs | -2.2% | 11.3% / 1.5% |
| `re2_compile_literal` | 2.687µs | 2.640µs | -1.7% | 10.4% / 15.1% |
| `re2_compile_alt` | 3.257µs | 3.251µs | -0.2% | 17.9% / 3.8% |
| `re2_compile_email` | 3.817µs | 3.854µs | +1.0% | 5.6% / 7.3% |
| `re2_search_literal` | 23.545µs | 23.278µs | -1.1% | 7.8% / 3.3% |
| `re2_search_alt` | 51.274µs | 49.527µs | -3.4% | 4.4% / 2.7% |
| `re2_search_class` | 123.099µs | 122.620µs | -0.4% | 4.7% / 3.1% |
| `re2_search_email` | 11.897µs | 11.583µs | -2.6% | 4.7% / 2.7% |
| `re2_dos_alt_explosion (200a)` | 81.699µs | 80.344µs | -1.7% | 8.1% / 1.8% |
| `re2_dos_nested_star (200a)` | 55.424µs | 54.946µs | -0.9% | 6.5% / 2.0% |
| `re2_dos_optional_chain (30a)` | 191.987µs | 193.302µs | +0.7% | 2.2% / 2.2% |
| `pcre_compile_literal` | 2.691µs | 2.583µs | -4.0% | 9.7% / 30.7% |
| `pcre_compile_email` | 3.759µs | 3.819µs | +1.6% | 4.4% / 23.7% |
| `pcre_compile_backref` | 3.180µs | 3.133µs | -1.5% | 13.8% / 25.9% |
| `pcre_compile_lookahead` | 2.747µs | 2.722µs | -0.9% | 18.7% / 27.5% |
| `pcre_search_literal` | 9.880µs | 9.820µs | -0.6% | 4.3% / 10.5% |
| `pcre_search_alt` | 38.201µs | 39.007µs | +2.1% | 3.1% / 11.5% |
| `pcre_search_email` | 5.197µs | 5.193µs | -0.1% | 2.5% / 14.6% |
| `pcre_backref` | 680ns | 659ns | -3.1% | 5.4% / 10.5% |
| `pcre_lookahead` | 117.063µs | 117.883µs | +0.7% | 2.4% / 10.3% |
| `pcre_neg_lookahead` | 741ns | 758ns | +2.3% | 6.6% / 9.8% |
| `pcre_atomic` | 1.339µs | 1.331µs | -0.6% | 3.7% / 8.7% |
| `pcre_named_captures` | 1.501µs | 1.543µs | +2.8% | 4.9% / 7.7% |
| `pcre_dos_bounded (step_limit=50k)` | 1.812ms | 1.846ms | +1.9% | 3.6% / 5.4% |
| `fuzzy_compile_default` | 464ns | 467ns | +0.6% | 8.0% / 1.5% |
| `fuzzy_compile_opts` | 464ns | 460ns | -0.9% | 3.0% / 2.8% |
| `fuzzy_distance_short` | 382ns | 374ns | -2.1% | 5.0% / 2.7% |
| `fuzzy_distance_long` | 1.837µs | 1.865µs | +1.5% | 4.0% / 2.8% |
| `fuzzy_match` | 388ns | 373ns | -3.9% | 7.0% / 2.1% |
| `fuzzy_search_short` | 2.074µs | 2.084µs | +0.5% | 4.2% / 2.6% |
| `fuzzy_search_long_256B` | 20.556µs | 20.961µs | +2.0% | 1.9% / 3.2% |
| `fuzzy_search_prefix` | 1.157µs | 1.194µs | +3.2% | 5.5% / 2.3% |
| `fuzzy_case_insensitive` | 444ns | 449ns | +1.1% | 5.2% / 4.0% |
| `fuzzy_medium_pattern_distance` | 11.022µs | 11.362µs | +3.1% | 2.0% / 2.9% |
| `vim_compile_magic` | 2.194µs | 2.212µs | +0.8% | 25.8% / 9.5% |
| `vim_compile_very_magic` | 2.154µs | 2.189µs | +1.6% | 27.9% / 12.3% |
| `vim_compile_nomagic` | 2.182µs | 2.256µs | +3.4% | 23.9% / 4.4% |
| `vim_compile_very_nomagic` | 2.192µs | 2.207µs | +0.7% | 25.4% / 4.3% |
| `vim_compile_zs_ze` | 2.432µs | 2.399µs | -1.4% | 18.3% / 8.0% |
| `vim_compile_posix` | 2.572µs | 2.570µs | -0.1% | 24.4% / 9.0% |
| `vim_search_magic` | 4.274µs | 4.249µs | -0.6% | 6.1% / 9.7% |
| `vim_search_very_magic` | 4.238µs | 4.258µs | +0.5% | 9.2% / 16.9% |
| `vim_search_nomagic` | 4.220µs | 4.227µs | +0.2% | 3.1% / 17.7% |
| `vim_search_very_nomagic` | 4.264µs | 4.246µs | -0.4% | 5.1% / 10.1% |
| `vim_search_zs_ze` | 1.561µs | 1.561µs | +0.0% | 9.0% / 23.4% |
| `vim_search_posix` | 1.744µs | 1.768µs | +1.4% | 5.2% / 12.3% |
| `vim_search_word_bound` | 1.557µs | 1.554µs | -0.2% | 4.8% / 19.5% |
| `niyama_noop` | 3ns | 3ns | +0.0% | 33.3% / 0.0% |

### Note — binary size

DCE smoke binary **323,432 B → 323,624 B (+192 B)**; non-DCE 401,256 B →
405,544 B (+4,288 B). The growth is the stdlib, not niyama. 6.6.6's
`io.cyr` was rewritten (277 changed lines in the diff), and cyrius 6.6.5 pads every
odd-depth x86 call site by 2 bytes. The engine sources are byte-identical
across the bump.

## v1.1.0 — pin bump (6.6.18 → 6.7.5) and the pcre heap backtrack stack (same-boot interleaved A/B)

**Date**: 2026-10-08
**Cyrius**: 6.6.18 (old pin) and 6.7.5 (new pin)
**Host**: Linux 7.2.8-arch1-2 x86_64, clocksource `hpet`

### Method

Three sides, each a clean `git archive` of one commit with `lib/` vendored by
its own pin's `cyrius deps` (`deps --verify` clean on all three):

- **P** = `9d45583` (1.0.13: 6.6.18 pin, recursive pcre matcher);
- **A** = `8c398d5` (6.7.5 pin, recursive pcre matcher);
- **B** = `bf77f03` (6.7.5 pin, the 1.1.0 explicit-stack matcher).

P → A isolates the toolchain bump; A → B isolates the matcher. Five
interleaved rounds of the full `cyrius bench` (all 6 harnesses), the side
order alternating each round (P A B, then B A P). Per-row **medians of
`avg`**; spread is each side's `(max − min) / median` over its 5 runs. The
timer floor measured 1.21–1.68 µs per clock read, on every side. As at
1.0.12, only `avg` is compared.

### Result — the pcre matcher (A → B, 13 pcre rows)

**8 rows faster by more than 5%, none slower beyond ±5%.** Mean **−22.1%**,
median **−27.1%**, range **−49.4% .. +2.8%**.

| Bench | A: recursive (median) | B: explicit stack (median) | Δ | spread A / B |
|---|---|---|---|---|
| `pcre_compile_literal` | 2.666µs | 2.707µs | +1.5% | 37.5% / 11.7% |
| `pcre_compile_email` | 3.858µs | 3.920µs | +1.6% | 49.9% / 5.1% |
| `pcre_compile_backref` | 3.214µs | 3.269µs | +1.7% | 8.0% / 7.2% |
| `pcre_compile_lookahead` | 2.704µs | 2.715µs | +0.4% | 6.3% / 8.9% |
| `pcre_search_literal` | 9.989µs | 10.271µs | +2.8% | 5.2% / 6.2% |
| `pcre_search_alt` | 39.721µs | 22.405µs | -43.6% | 7.7% / 6.8% |
| `pcre_search_email` | 5.264µs | 3.445µs | -34.6% | 6.7% / 5.2% |
| `pcre_backref` | 683ns | 500ns | -26.8% | 7.5% / 7.2% |
| `pcre_lookahead` | 121.357µs | 61.383µs | -49.4% | 13.6% / 5.8% |
| `pcre_neg_lookahead` | 755ns | 509ns | -32.6% | 5.8% / 6.7% |
| `pcre_atomic` | 1.334µs | 973ns | -27.1% | 5.5% / 15.4% |
| `pcre_named_captures` | 1.542µs | 968ns | -37.2% | 6.0% / 16.3% |
| `pcre_dos_bounded (step_limit=50k)` | 1.893ms | 1.049ms | -44.6% | 4.9% / 4.9% |

The searches and feature rows gain because the recursive matcher paid a
native call plus a 160-byte save-snapshot copy at every SPLIT, where the stack
pushes one 8-byte word. `pcre_search_literal` (+2.8%, inside both sides'
5–6% spread) is the per-start-offset overhead of a search that fails at the
first byte ~120 times. A first draft measured +14% here: it declared ~30
scratch locals at the top of the matcher, and an initialiser runs where it
stands, so every start offset paid a store per local. They now live in the
blocks that use them, and SAVE does not trail on an empty stack.
The four compile rows (+0.4% .. +1.7%) carry the new loop analysis, which
runs only on `*` / `+` / `{n,}` bodies.

### Result — the toolchain bump (P → A, all 58 rows)

**No regression.** 57 per-engine rows: mean **−1.34%**, median **−1.30%**,
range **−5.5% .. +3.3%**; the 4 rows past ±5% are all faster. The 58th row,
`niyama_noop`, reads 3 ns → 4 ns: one nanosecond at the timer's resolution.

| Bench | 6.6.18 (median) | 6.7.5 (median) | Δ | spread old / new |
|---|---|---|---|---|
| `niyama_noop` | 3ns | 4ns | +33.3% | 33.3% / 100.0% |
| `vim_compile_magic` | 2.271µs | 2.235µs | -1.6% | 29.7% / 26.0% |
| `vim_compile_very_magic` | 2.257µs | 2.182µs | -3.3% | 41.9% / 29.1% |
| `vim_compile_nomagic` | 2.280µs | 2.274µs | -0.3% | 33.0% / 28.0% |
| `vim_compile_very_nomagic` | 2.313µs | 2.232µs | -3.5% | 40.8% / 23.5% |
| `vim_compile_zs_ze` | 2.513µs | 2.498µs | -0.6% | 59.8% / 31.0% |
| `vim_compile_posix` | 2.696µs | 2.622µs | -2.7% | 44.8% / 31.1% |
| `vim_search_magic` | 4.420µs | 4.373µs | -1.1% | 105.4% / 112.8% |
| `vim_search_very_magic` | 4.425µs | 4.422µs | -0.1% | 30.5% / 29.0% |
| `vim_search_nomagic` | 4.421µs | 4.405µs | -0.4% | 115.1% / 21.8% |
| `vim_search_very_nomagic` | 4.425µs | 4.429µs | +0.1% | 115.7% / 14.0% |
| `vim_search_zs_ze` | 1.613µs | 1.614µs | +0.1% | 117.2% / 13.1% |
| `vim_search_posix` | 1.805µs | 1.801µs | -0.2% | 118.4% / 13.4% |
| `vim_search_word_bound` | 1.638µs | 1.608µs | -1.8% | 114.0% / 14.4% |
| `pcre_compile_literal` | 2.691µs | 2.666µs | -0.9% | 14.3% / 37.5% |
| `pcre_compile_email` | 3.933µs | 3.858µs | -1.9% | 4.8% / 49.9% |
| `pcre_compile_backref` | 3.229µs | 3.214µs | -0.5% | 11.6% / 8.0% |
| `pcre_compile_lookahead` | 2.861µs | 2.704µs | -5.5% | 6.2% / 6.3% |
| `pcre_search_literal` | 10.263µs | 9.989µs | -2.7% | 27.3% / 5.2% |
| `pcre_search_alt` | 39.589µs | 39.721µs | +0.3% | 45.0% / 7.7% |
| `pcre_search_email` | 5.266µs | 5.264µs | -0.0% | 17.9% / 6.7% |
| `pcre_backref` | 699ns | 683ns | -2.3% | 21.9% / 7.5% |
| `pcre_lookahead` | 121.043µs | 121.357µs | +0.3% | 22.3% / 13.6% |
| `pcre_neg_lookahead` | 788ns | 755ns | -4.2% | 11.0% / 5.8% |
| `pcre_atomic` | 1.334µs | 1.334µs | +0.0% | 14.8% / 5.5% |
| `pcre_named_captures` | 1.527µs | 1.542µs | +1.0% | 11.9% / 6.0% |
| `pcre_dos_bounded (step_limit=50k)` | 1.917ms | 1.893ms | -1.3% | 6.2% / 4.9% |
| `fuzzy_compile_default` | 490ns | 464ns | -5.3% | 16.7% / 2.8% |
| `fuzzy_compile_opts` | 490ns | 463ns | -5.5% | 16.7% / 5.0% |
| `fuzzy_distance_short` | 381ns | 381ns | +0.0% | 15.7% / 4.2% |
| `fuzzy_distance_long` | 1.973µs | 1.930µs | -2.2% | 13.9% / 6.9% |
| `fuzzy_match` | 385ns | 378ns | -1.8% | 14.3% / 5.0% |
| `fuzzy_search_short` | 2.166µs | 2.194µs | +1.3% | 22.7% / 7.8% |
| `fuzzy_search_long_256B` | 21.403µs | 21.218µs | -0.9% | 14.8% / 6.6% |
| `fuzzy_search_prefix` | 1.225µs | 1.179µs | -3.8% | 21.3% / 7.2% |
| `fuzzy_case_insensitive` | 467ns | 456ns | -2.4% | 12.8% / 8.8% |
| `fuzzy_medium_pattern_distance` | 11.716µs | 11.386µs | -2.8% | 14.2% / 8.1% |
| `re2_compile_literal` | 2.678µs | 2.622µs | -2.1% | 46.9% / 11.7% |
| `re2_compile_alt` | 3.241µs | 3.349µs | +3.3% | 63.7% / 11.0% |
| `re2_compile_email` | 3.884µs | 3.818µs | -1.7% | 62.2% / 11.0% |
| `re2_search_literal` | 24.192µs | 23.648µs | -2.2% | 100.9% / 11.2% |
| `re2_search_alt` | 51.232µs | 50.839µs | -0.8% | 15.9% / 5.5% |
| `re2_search_class` | 125.467µs | 127.690µs | +1.8% | 18.5% / 9.5% |
| `re2_search_email` | 12.213µs | 12.048µs | -1.4% | 17.0% / 9.3% |
| `re2_dos_alt_explosion (200a)` | 82.355µs | 83.243µs | +1.1% | 12.1% / 8.8% |
| `re2_dos_nested_star (200a)` | 57.905µs | 56.945µs | -1.7% | 12.6% / 12.1% |
| `re2_dos_optional_chain (30a)` | 199.537µs | 203.958µs | +2.2% | 11.2% / 7.0% |
| `bre_compile_literal` | 2.171µs | 2.158µs | -0.6% | 17.5% / 10.2% |
| `bre_compile_dot_star` | 2.349µs | 2.410µs | +2.6% | 12.4% / 12.7% |
| `bre_compile_quantifier` | 2.375µs | 2.372µs | -0.1% | 33.0% / 17.5% |
| `bre_compile_group` | 2.292µs | 2.199µs | -4.1% | 33.6% / 38.5% |
| `bre_search_literal_hit` | 24.137µs | 23.921µs | -0.9% | 44.8% / 16.8% |
| `bre_search_literal_miss` | 4.403µs | 4.238µs | -3.7% | 37.1% / 19.3% |
| `bre_search_dot_star` | 108.710µs | 102.884µs | -5.4% | 20.0% / 4.2% |
| `bre_search_class` | 1.404µs | 1.374µs | -2.1% | 12.5% / 7.6% |
| `bre_search_quantifier` | 1.884µs | 1.855µs | -1.5% | 14.1% / 12.5% |
| `bre_search_anchored` | 1.177µs | 1.161µs | -1.4% | 10.0% / 13.5% |
| `bre_search_group` | 14.023µs | 13.854µs | -1.2% | 11.4% / 16.3% |

### Note — binary size

DCE smoke binary **328,072 B → 328,936 B (+864 B)**; non-DCE 414,088 B →
427,240 B (+13,152 B). The growth is the 6.7.5 stdlib: the smoke entry
links no engine, so the matcher rewrite does not move it. 1.1.0's banner,
which reads `CYRIUS_PKG_VERSION`, nets 0 B: the released 1.1.0 DCE build is
also 328,936 B.

## v1.2.0 — pin bump (6.7.5 → 6.7.18), the single-pass search, GNU BRE and backreferences (same-boot interleaved A/B)

**Date**: 2026-12-05
**Cyrius**: 6.7.5 (old pin) and 6.7.18 (new pin)
**Host**: Linux 7.3.6-arch1-2 x86_64, clocksource `hpet`

### Method

Three sides, each with `lib/` vendored by its own pin's `cyrius deps`
(`deps --verify` clean on all three):

- **P** = `8df7fb3` (1.1.0: 6.7.5 pin);
- **A** = `8df7fb3` with the pin moved to 6.7.18 and `lib/` re-vendored;
- **B** = the 1.2.0 tree (6.7.18 pin, ADR 0013).

P → A isolates the toolchain bump; A → B isolates the source. Five
interleaved rounds of the full `cyrius bench` (all 6 harnesses), the side
order alternating each round (P A B, then B A P). Per-row **medians of
`avg`**; spread is each side's `(max − min) / median` over its 5 runs. As at
1.1.0, only `avg` is compared. B adds 7 rows (below) that P and A do not
have.

### Result — the source (A → B, bre and re2 rows)

**All 14 search / match rows faster, −25.7% .. −94.2%.** The 7 compile rows
move −1.6% .. +3.1% (the new parser state: closed-group set, class caches,
the flags word).

| Bench | A: 1.1.0 (median) | B: 1.2.0 (median) | Δ | spread A / B |
|---|---|---|---|---|
| `re2_compile_literal` | 2.579µs | 2.640µs | +2.4% | 2.2% / 2.3% |
| `re2_compile_alt` | 3.194µs | 3.268µs | +2.3% | 6.2% / 3.2% |
| `re2_compile_email` | 3.683µs | 3.777µs | +2.6% | 1.6% / 13.7% |
| `re2_search_literal` | 23.010µs | 1.360µs | -94.1% | 1.2% / 29.5% |
| `re2_search_alt` | 49.315µs | 18.182µs | -63.1% | 0.7% / 10.0% |
| `re2_search_class` | 121.635µs | 14.764µs | -87.9% | 0.9% / 5.1% |
| `re2_search_email` | 11.546µs | 3.935µs | -65.9% | 0.8% / 3.7% |
| `re2_dos_alt_explosion (200a)` | 79.963µs | 40.525µs | -49.3% | 1.0% / 4.5% |
| `re2_dos_nested_star (200a)` | 54.777µs | 30.915µs | -43.6% | 0.9% / 4.6% |
| `re2_dos_optional_chain (30a)` | 190.701µs | 57.615µs | -69.8% | 1.0% / 8.1% |
| `bre_compile_literal` | 2.033µs | 2.001µs | -1.6% | 54.5% / 31.4% |
| `bre_compile_dot_star` | 2.161µs | 2.224µs | +2.9% | 96.2% / 24.1% |
| `bre_compile_quantifier` | 2.227µs | 2.297µs | +3.1% | 43.2% / 14.0% |
| `bre_compile_group` | 2.089µs | 2.132µs | +2.1% | 28.3% / 9.8% |
| `bre_search_literal_hit` | 22.682µs | 1.312µs | -94.2% | 125.7% / 9.1% |
| `bre_search_literal_miss` | 4.032µs | 244ns | -93.9% | 118.5% / 8.6% |
| `bre_search_dot_star` | 98.975µs | 38.157µs | -61.4% | 109.0% / 8.7% |
| `bre_search_class` | 1.319µs | 980ns | -25.7% | 116.1% / 10.3% |
| `bre_search_quantifier` | 1.755µs | 686ns | -60.9% | 117.7% / 10.6% |
| `bre_search_anchored` | 1.120µs | 648ns | -42.1% | 116.0% / 8.6% |
| `bre_search_group` | 13.410µs | 7.041µs | -47.5% | 110.0% / 25.7% |

Where it comes from:

- **The single pass** removes the per-offset restart. On these short inputs
  the old quadratic term is small, so most of the gain is the next two.
- **The first-byte skip.** `needle`, `foobar` and `cat|...`-style programs
  that start with a literal byte skip to its next occurrence while no
  thread is live and plant no seed at other bytes: `bre_search_literal_*`
  and `re2_search_literal` −94%.
- **Fewer save slots per thread.** A thread copies 2 slots per group plus
  group 0 instead of all 20, several times per byte. That is the gain on
  rows with no leading literal (`re2_dos_*` are `match` calls, −44% ..
  −70%).

The A-side bre search rows carry a 109–126% spread from one slow round;
their medians agree with P's within ±1% (below), so the comparison stands.

The other 37 rows (vim, pcre, fuzzy, `niyama_noop`) have unchanged source.
They move −1.1% .. +5.1%; `vim_compile_very_magic` (+5.0%) and
`vim_compile_nomagic` (+5.1%) sit inside their own 6–14% spreads, and the
vim bench binary is **byte-identical** on A and B (`cmp`), so both are
noise.

### Result — the toolchain bump (P → A, all 58 rows)

**No regression.** 57 per-engine rows: mean **+0.16%**, median **+0.16%**,
range **−1.6% .. +4.2%**; none beyond ±5%. `niyama_noop` 3 ns → 3 ns.

| Bench | 6.7.5 (median) | 6.7.18 (median) | Δ | spread old / new |
|---|---|---|---|---|
| `vim_compile_magic` | 2.133µs | 2.152µs | +0.9% | 1.8% / 7.8% |
| `vim_compile_very_magic` | 2.127µs | 2.131µs | +0.2% | 6.7% / 10.8% |
| `vim_compile_nomagic` | 2.148µs | 2.114µs | -1.6% | 4.4% / 7.9% |
| `vim_compile_very_nomagic` | 2.163µs | 2.177µs | +0.6% | 20.2% / 4.3% |
| `vim_compile_zs_ze` | 2.382µs | 2.417µs | +1.5% | 17.4% / 2.9% |
| `vim_compile_posix` | 2.494µs | 2.521µs | +1.1% | 5.6% / 4.1% |
| `vim_search_magic` | 4.171µs | 4.172µs | +0.0% | 2.3% / 1.2% |
| `vim_search_very_magic` | 4.160µs | 4.159µs | -0.0% | 1.2% / 0.7% |
| `vim_search_nomagic` | 4.181µs | 4.146µs | -0.8% | 1.2% / 1.8% |
| `vim_search_very_nomagic` | 4.161µs | 4.142µs | -0.5% | 0.8% / 1.3% |
| `vim_search_zs_ze` | 1.535µs | 1.515µs | -1.3% | 1.1% / 1.1% |
| `vim_search_posix` | 1.696µs | 1.701µs | +0.3% | 1.7% / 0.9% |
| `vim_search_word_bound` | 1.523µs | 1.523µs | +0.0% | 1.1% / 3.1% |
| `re2_compile_literal` | 2.550µs | 2.579µs | +1.1% | 1.3% / 2.2% |
| `re2_compile_alt` | 3.200µs | 3.194µs | -0.2% | 2.9% / 6.2% |
| `re2_compile_email` | 3.713µs | 3.683µs | -0.8% | 3.4% / 1.6% |
| `re2_search_literal` | 23.072µs | 23.010µs | -0.3% | 0.9% / 1.2% |
| `re2_search_alt` | 49.421µs | 49.315µs | -0.2% | 0.9% / 0.7% |
| `re2_search_class` | 121.233µs | 121.635µs | +0.3% | 1.6% / 0.9% |
| `re2_search_email` | 11.517µs | 11.546µs | +0.3% | 1.5% / 0.8% |
| `re2_dos_alt_explosion (200a)` | 80.131µs | 79.963µs | -0.2% | 1.9% / 1.0% |
| `re2_dos_nested_star (200a)` | 54.487µs | 54.777µs | +0.5% | 1.7% / 0.9% |
| `re2_dos_optional_chain (30a)` | 190.868µs | 190.701µs | -0.1% | 2.5% / 1.0% |
| `pcre_compile_literal` | 2.622µs | 2.586µs | -1.4% | 14.0% / 3.3% |
| `pcre_compile_email` | 3.864µs | 3.872µs | +0.2% | 10.0% / 2.3% |
| `pcre_compile_backref` | 3.152µs | 3.168µs | +0.5% | 10.3% / 3.9% |
| `pcre_compile_lookahead` | 2.685µs | 2.662µs | -0.9% | 11.5% / 4.0% |
| `pcre_search_literal` | 10.031µs | 10.056µs | +0.2% | 0.7% / 0.7% |
| `pcre_search_alt` | 21.353µs | 21.523µs | +0.8% | 0.9% / 0.5% |
| `pcre_search_email` | 3.253µs | 3.277µs | +0.7% | 0.6% / 0.5% |
| `pcre_backref` | 473ns | 472ns | -0.2% | 7.2% / 4.9% |
| `pcre_lookahead` | 57.706µs | 57.919µs | +0.4% | 1.2% / 0.7% |
| `pcre_neg_lookahead` | 487ns | 486ns | -0.2% | 0.4% / 0.8% |
| `pcre_atomic` | 906ns | 926ns | +2.2% | 0.7% / 1.2% |
| `pcre_named_captures` | 906ns | 893ns | -1.4% | 1.3% / 1.0% |
| `pcre_dos_bounded (step_limit=50k)` | 983.354µs | 980.095µs | -0.3% | 1.4% / 0.9% |
| `niyama_noop` | 3ns | 3ns | +0.0% | 0.0% / 0.0% |
| `fuzzy_compile_default` | 459ns | 456ns | -0.7% | 1.1% / 1.3% |
| `fuzzy_compile_opts` | 459ns | 455ns | -0.9% | 0.9% / 1.8% |
| `fuzzy_distance_short` | 368ns | 369ns | +0.3% | 0.8% / 0.8% |
| `fuzzy_distance_long` | 1.836µs | 1.839µs | +0.2% | 0.8% / 0.6% |
| `fuzzy_match` | 372ns | 373ns | +0.3% | 0.3% / 0.3% |
| `fuzzy_search_short` | 2.098µs | 2.087µs | -0.5% | 0.6% / 0.8% |
| `fuzzy_search_long_256B` | 20.720µs | 20.733µs | +0.1% | 1.6% / 0.6% |
| `fuzzy_search_prefix` | 1.155µs | 1.163µs | +0.7% | 0.5% / 0.5% |
| `fuzzy_case_insensitive` | 447ns | 444ns | -0.7% | 0.4% / 0.9% |
| `fuzzy_medium_pattern_distance` | 11.204µs | 11.199µs | -0.0% | 4.1% / 0.8% |
| `bre_compile_literal` | 1.951µs | 2.033µs | +4.2% | 2.4% / 54.5% |
| `bre_compile_dot_star` | 2.160µs | 2.161µs | +0.0% | 2.8% / 96.2% |
| `bre_compile_quantifier` | 2.211µs | 2.227µs | +0.7% | 3.3% / 43.2% |
| `bre_compile_group` | 2.048µs | 2.089µs | +2.0% | 1.7% / 28.3% |
| `bre_search_literal_hit` | 22.716µs | 22.682µs | -0.1% | 0.4% / 125.7% |
| `bre_search_literal_miss` | 4.045µs | 4.032µs | -0.3% | 0.6% / 118.5% |
| `bre_search_dot_star` | 98.444µs | 98.975µs | +0.5% | 0.8% / 109.0% |
| `bre_search_class` | 1.315µs | 1.319µs | +0.3% | 1.4% / 116.1% |
| `bre_search_quantifier` | 1.748µs | 1.755µs | +0.4% | 1.3% / 117.7% |
| `bre_search_anchored` | 1.110µs | 1.120µs | +0.9% | 1.1% / 116.0% |
| `bre_search_group` | 13.349µs | 13.410µs | +0.5% | 0.7% / 110.0% |

### New rows (B only)

| Bench | B (median) | spread |
|---|---|---|
| `re2_search_long_line_8k` | 1.171ms | 15.2% |
| `re2_search_alt_longest` | 25.476µs | 11.4% |
| `bre_search_long_line_8k` | 1.045ms | 8.7% |
| `bre_search_alternation` | 15.981µs | 2.7% |
| `bre_search_gnu_word` | 11.131µs | 3.0% |
| `bre_backref_doubled` | 15.359µs | 4.3% |
| `bre_backref_repeated_word` | 5.172µs | 3.6% |

`*_search_long_line_8k` is the issue's row: `a.*b` over 8,000 `a`, no
match. 1.1.0 took 6.8 s (bre) / 7.0 s (re2) per call — 100 iterations would
not finish in a bench run, so P and A do not carry it.

### Per-line search over 300,000 lines (the issue's `grep -c` fixture)

`python3 -c "print('\n'.join('line %06d of the fixture text, padded out a little' % i for i in range(1, 300001)))"`
(15.9 MB). A scratch harness reads it from stdin and calls
`niyama_<engine>_search_at` once per line, as a `grep -c` does; built
against `git show 8df7fb3:dist/niyama.cyr` and against 1.2.0's `dist/`,
same 6.7.18 toolchain, one run each (single runs; the factors are far
outside run-to-run noise).

| Pattern | bre 1.1.0 | bre 1.2.0 | re2 1.1.0 | re2 1.2.0 | GNU grep 3.12 (issue) |
|---|---|---|---|---|---|
| `line.*005` | 6,133 ms | 1,389 ms | 6,301 ms | 1,498 ms | 40 ms |
| `[0-9][0-9]5 of` | 3,014 ms | 889 ms | 3,160 ms | 1,095 ms | 14 ms |
| `fixture` | 1,382 ms | 205 ms | 1,378 ms | 212 ms | 10 ms |

The single pass alone took `line.*005` to 4,878 ms; the first-byte skip and
the trimmed save slots took it the rest of the way. GNU grep's column is the
issue's measurement, not re-run here (this host's `grep` is ugrep). The
remaining gap is per-thread work, not the algorithm: roadmap § Maintenance.

Backreference patterns over the same fixture (bre only; 1.1.0 refused
them): `\(.\)\1` 915 ms, `\([a-z]*\) \1` 548 ms, `^\(.*\)\1$` 2,432 ms.

DCE smoke binary **328,936 B → 328,968 B (+32 B)**, all of it the 6.7.18
stdlib: the A side (1.1.0 source on 6.7.18) is also 328,968 B. The smoke
entry links no engine.

## v1.2.1 — P(-1): the vim single pass, honest budgets, right-sized NFAs and the required-literal prefilter (same-boot interleaved A/B)

**Date**: 2026-12-05
**Cyrius**: 6.7.18 (both sides)
**Host**: Linux 7.3.6-arch1-2 x86_64, clocksource `hpet`

### Method

Two sides on the same pin and the same vendored `lib/`:

- **A** = `5f21e38` (the 1.2.0 release);
- **B** = the 1.2.1 tree (ADR 0014).

Five interleaved rounds of the full `cyrius bench` (all 6 harnesses, side
order A B each round), per-row **medians of `avg`**; spread is each side's
`(max − min) / median` over its 5 runs. B adds 2 vim rows (below).

A first run (same method) put four sub-microsecond rows 4–8% slower:
- two bre rows paid the literal check's call, and a scan for a literal that
  follows `^`;
- pcre reset its 16 recursion registers on every call.

Before the run below, the analysis started skipping a run that sits after a
leading anchor, the check was skipped when an NFA has no literals, and the
pcre registers reset only when a recursion had run.

### Result (A → B, all 64 rows)

**64 rows: median −1.5%, mean −18.1%, worst +4.6%** (`bre_search_literal_miss`,
11 ns of fixed per-call work).
- **Compiles**: bre and vim −27% to −41%, pcre −5% to −11%. A compile now
  writes into one scratch NFA and copies out what it used, where it took a
  fresh ~68 KB `alloc()` each time.
- **vim search**: −41% to −55%. The single pass, the first-byte skip and the
  trimmed save slots.
- **Absent tail literal**: the 8 KB `a.*b` rows (−98.5% / −98.7%) and re2's
  `(a|a)*b` / `(a*)*b` DoS rows (−99%) stop at the scan: their subject has no
  `b`.
- **Literal present**: the remaining search rows, where the literal is there,
  stay within ±3.3%.

| Bench | 1.2.0 | 1.2.1 | Δ | spread 1.2.0 / 1.2.1 |
|---|---|---|---|---|
| `bre_compile_literal` | 1.925 µs | 1.128 µs | -41.4% | 0.7% / 0.7% |
| `bre_compile_dot_star` | 2.166 µs | 1.537 µs | -29.0% | 2.9% / 4.2% |
| `bre_compile_quantifier` | 2.274 µs | 1.652 µs | -27.4% | 2.3% / 1.5% |
| `bre_compile_group` | 2.033 µs | 1.389 µs | -31.7% | 4.4% / 0.9% |
| `bre_search_literal_hit` | 1.281 µs | 1.264 µs | -1.3% | 1.2% / 5.0% |
| `bre_search_literal_miss` | 239 ns | 250 ns | +4.6% | 1.7% / 2.8% |
| `bre_search_dot_star` | 37.466 µs | 38.328 µs | +2.3% | 0.4% / 1.7% |
| `bre_search_class` | 962 ns | 959 ns | -0.3% | 2.5% / 4.0% |
| `bre_search_quantifier` | 675 ns | 679 ns | +0.6% | 0.9% / 4.1% |
| `bre_search_anchored` | 640 ns | 645 ns | +0.8% | 0.8% / 3.1% |
| `bre_search_group` | 6.867 µs | 6.852 µs | -0.2% | 0.9% / 4.0% |
| `bre_search_long_line_8k` | 1.021 ms | 14.820 µs | -98.5% | 0.9% / 0.7% |
| `bre_search_alternation` | 15.558 µs | 15.320 µs | -1.5% | 1.6% / 1.5% |
| `bre_search_gnu_word` | 10.847 µs | 11.207 µs | +3.3% | 1.2% / 0.7% |
| `bre_backref_doubled` | 14.916 µs | 14.668 µs | -1.7% | 1.3% / 2.1% |
| `bre_backref_repeated_word` | 5.030 µs | 5.141 µs | +2.2% | 2.1% / 1.1% |
| `re2_compile_literal` | 2.524 µs | 2.321 µs | -8.0% | 7.6% / 2.4% |
| `re2_compile_alt` | 3.127 µs | 3.182 µs | +1.8% | 8.2% / 0.8% |
| `re2_compile_email` | 3.617 µs | 3.588 µs | -0.8% | 4.8% / 0.8% |
| `re2_search_literal` | 1.314 µs | 1.307 µs | -0.5% | 1.1% / 1.8% |
| `re2_search_alt` | 17.361 µs | 17.101 µs | -1.5% | 0.9% / 1.2% |
| `re2_search_class` | 14.352 µs | 14.152 µs | -1.4% | 1.0% / 0.9% |
| `re2_search_email` | 3.772 µs | 3.804 µs | +0.8% | 1.5% / 2.0% |
| `re2_dos_alt_explosion (200a)` | 38.626 µs | 405 ns | -99.0% | 1.4% / 5.2% |
| `re2_dos_nested_star (200a)` | 29.453 µs | 406 ns | -98.6% | 1.5% / 5.4% |
| `re2_dos_optional_chain (30a)` | 56.148 µs | 50.944 µs | -9.3% | 0.7% / 1.2% |
| `re2_search_long_line_8k` | 1.116 ms | 14.656 µs | -98.7% | 1.5% / 3.3% |
| `re2_search_alt_longest` | 24.339 µs | 23.974 µs | -1.5% | 1.2% / 1.2% |
| `pcre_compile_literal` | 2.502 µs | 2.243 µs | -10.4% | 2.0% / 2.4% |
| `pcre_compile_email` | 3.734 µs | 3.551 µs | -4.9% | 0.4% / 2.4% |
| `pcre_compile_backref` | 3.097 µs | 2.770 µs | -10.6% | 1.0% / 1.0% |
| `pcre_compile_lookahead` | 2.599 µs | 2.358 µs | -9.3% | 4.2% / 1.4% |
| `pcre_search_literal` | 9.853 µs | 9.848 µs | -0.1% | 0.8% / 1.2% |
| `pcre_search_alt` | 21.042 µs | 20.913 µs | -0.6% | 0.7% / 1.3% |
| `pcre_search_email` | 3.193 µs | 3.218 µs | +0.8% | 1.5% / 1.1% |
| `pcre_backref` | 461 ns | 465 ns | +0.9% | 2.8% / 1.1% |
| `pcre_lookahead` | 56.906 µs | 58.368 µs | +2.6% | 0.9% / 1.2% |
| `pcre_neg_lookahead` | 476 ns | 486 ns | +2.1% | 1.3% / 0.8% |
| `pcre_atomic` | 908 ns | 884 ns | -2.6% | 1.8% / 1.5% |
| `pcre_named_captures` | 880 ns | 882 ns | +0.2% | 1.9% / 1.1% |
| `pcre_dos_bounded (step_limit=50k)` | 964.539 µs | 949.763 µs | -1.5% | 1.5% / 0.4% |
| `fuzzy_compile_default` | 448 ns | 448 ns | +0.0% | 0.7% / 0.7% |
| `fuzzy_compile_opts` | 446 ns | 446 ns | +0.0% | 1.8% / 2.2% |
| `fuzzy_distance_short` | 359 ns | 360 ns | +0.3% | 1.4% / 1.9% |
| `fuzzy_distance_long` | 1.804 µs | 1.796 µs | -0.4% | 1.4% / 1.9% |
| `fuzzy_match` | 364 ns | 364 ns | +0.0% | 1.1% / 1.4% |
| `fuzzy_search_short` | 2.037 µs | 2.022 µs | -0.7% | 1.0% / 1.3% |
| `fuzzy_search_long_256B` | 20.242 µs | 20.317 µs | +0.4% | 1.1% / 1.4% |
| `fuzzy_search_prefix` | 1.140 µs | 1.144 µs | +0.4% | 0.8% / 1.0% |
| `fuzzy_case_insensitive` | 436 ns | 438 ns | +0.5% | 2.3% / 0.5% |
| `fuzzy_medium_pattern_distance` | 10.963 µs | 10.980 µs | +0.2% | 0.8% / 0.6% |
| `vim_compile_magic` | 2.077 µs | 1.264 µs | -39.1% | 1.0% / 1.6% |
| `vim_compile_very_magic` | 2.084 µs | 1.257 µs | -39.7% | 1.3% / 2.0% |
| `vim_compile_nomagic` | 2.106 µs | 1.264 µs | -40.0% | 2.6% / 1.5% |
| `vim_compile_very_nomagic` | 2.084 µs | 1.261 µs | -39.5% | 1.8% / 1.7% |
| `vim_compile_zs_ze` | 2.360 µs | 1.655 µs | -29.9% | 1.2% / 1.0% |
| `vim_compile_posix` | 2.479 µs | 1.469 µs | -40.7% | 3.2% / 1.0% |
| `vim_search_magic` | 4.095 µs | 1.907 µs | -53.4% | 1.0% / 1.4% |
| `vim_search_very_magic` | 4.091 µs | 1.907 µs | -53.4% | 1.4% / 1.5% |
| `vim_search_nomagic` | 4.090 µs | 1.906 µs | -53.4% | 1.0% / 1.4% |
| `vim_search_very_nomagic` | 4.090 µs | 1.911 µs | -53.3% | 1.3% / 2.3% |
| `vim_search_zs_ze` | 1.506 µs | 688 ns | -54.3% | 3.6% / 1.3% |
| `vim_search_posix` | 1.665 µs | 755 ns | -54.7% | 6.3% / 1.3% |
| `vim_search_word_bound` | 1.499 µs | 890 ns | -40.6% | 1.5% / 0.6% |
| `niyama_noop` | 3 ns | 3 ns | +0.0% | 0.0% / 33.3% |

### New rows (B only)

| Bench | 1.2.1 | spread |
|---|---|---|
| `vim_search_long_line_8k` | 14.851 µs | 1.1% |
| `vim_search_utf8` | 3.022 µs | 1.3% |

`vim_search_long_line_8k` is the issue 2026-11-03 row for vim: `a.*b` over
8,000 `a`. A run per offset made it quadratic in 1.2.0; the 1.2.1 single pass
measured 1.09 ms before the prefilter, which now ends it at the scan.

### Per-line search over 300,000 lines (the issue's `grep -c` fixture)

The 1.2.0 fixture and harness, extended to vim, built against the 1.2.0 and
1.2.1 sources on the same pin. The second of two runs per side; the first
agreed within 2% except for re2's 1.2.0 `line.*005`, at 2,023 ms.

| Pattern | bre 1.2.0 → 1.2.1 | re2 1.2.0 → 1.2.1 | vim 1.2.0 → 1.2.1 | GNU grep 3.12 (issue) |
|---|---|---|---|---|
| `line.*005` | 1,374 → **62 ms** | 1,489 → **60 ms** | 6,095 → **59 ms** | 40 ms |
| `[0-9][0-9]5 of` | 881 → **89 ms** | 962 → **91 ms** | 3,005 → **88 ms** | 14 ms |
| `fixture` | 202 → 198 ms | 209 → 206 ms | 1,367 → **201 ms** | 10 ms |

Counts are identical on both sides (1,899 / 30,000 / 300,000).
- `line.*005` and `[0-9][0-9]5 of` skip most lines at the literal scan,
  for `005` and `5 of`.
- `fixture` is a leading literal, which the first-byte skip already
  handled; vim gained the single pass.
- What remains against GNU grep is the per-thread cost on the lines that do
  hold the literal (the `fixture` row), which a DFA would address (ADR 0014
  § Alternatives).

### The audit's repros (one run each)

| Repro | 1.2.0 | 1.2.1 |
|---|---|---|
| bre `\(a*\)b.*\1c`, 80,000 a · b · 160,000 a | 26,346 ms | 22 ms |
| pcre `(a*)\1b`, 200,000 a | 28,691 ms | 99 ms |
| pcre `(?<n>b)?a(?P>n)?(?R)?`, 100,000 a · c | 39,559 ms | 75 ms |

Same answers on both sides (-1 / step limit; -1; no match).

### Note — heap per compile

`alloc_used()` over 1,000 compiles of a small pattern:

| Engine | 1.2.0 | 1.2.1 |
|---|---|---|
| bre | 67,808 B | 384 B |
| re2 | 68,200 B | 808 B |
| pcre | 68,200 B | 808 B |
| vim | 67,800 B | 376 B |
| a failed vim compile | 67,800 B | 0 B |

DCE smoke binary **328,968 B → 328,968 B**; the smoke entry links no engine.

## v1.2.5 — the literals by words (instructions, 1.2.4 against 1.2.5)

**Date**: 2026-12-26
**Cyrius**: 6.8.4, both sides
**Host**: x86_64 Linux; aarch64 and riscv64 under qemu-user 11.2

### Method

Counted, not timed: the box was shared with other builds, and an instruction count does not move with the load. Each side
is its `dist/niyama.cyr` in one program that compiles a pattern and searches one subject N times. The figure is the
count of N searches less the count of none, over N: `perf stat -e instructions:u` with N = 2,000 on x86_64, one line a
translated instruction (`-one-insn-per-tb -d exec`) with N = 10 under qemu.

An instruction count is not a time. `memchr` waits for its own results where a byte loop runs ahead, so a call costs
about 5 steps of the loop in instructions and 7 to 10 in time. The numbers in the source (8, 12, 16, 24, 192) were
chosen by times on x86_64, aarch64 and riscv64 hardware.

### The fixture of § v1.2.1, millions of instructions (x86_64)

One search a line, then one search of all 15,900,000 bytes for something that is not there. The counts found are the
same on both sides (1,899 / 30,000 / 300,000 / 0).

| Pattern | bre | re2 | vim |
|---|---|---|---|
| `line.*005` | 707 → 538 (−24 %) | 699 → 530 (−24 %) | 693 → 524 (−24 %) |
| `[0-9][0-9]5 of` | 1,083 → 930 (−14 %) | 1,124 → 971 (−14 %) | 1,108 → 956 (−14 %) |
| `fixture` | 2,485 → 2,457 (−1.1 %) | 2,628 → 2,600 (−1.1 %) | 2,658 → 2,630 (−1.1 %) |
| `Zebra` (the skip) | 413 → 77 (−81 %) | 413 → 77 (−81 %) | 413 → 77 (−81 %) |
| `[a-z]Zebra` (the literal test) | 365 → 77 (−79 %) | 365 → 77 (−79 %) | 365 → 77 (−79 %) |
| `\(Z\)\1` (the backreference matcher's skip) | 413 → 77 (−81 %) | | |

### Short subjects, instructions a search (bre)

Nothing is found in any of them. English is `it was then that all of them saw the old house on the hill again. `,
repeated; Russian and Japanese are one sentence each, repeated.

| Pattern, subject | bytes | x86_64 | aarch64 | riscv64 |
|---|--:|---|---|---|
| `xyz`, English | 16 | 1,507 → 1,451 (−3.7 %) | 1,687 → 1,621 (−3.9 %) | 2,654 → 2,501 (−5.8 %) |
| `xyz`, English | 64 | 2,755 → 1,758 (−36 %) | 2,791 → 1,887 (−32 %) | 4,718 → 3,048 (−35 %) |
| `xyz`, English | 256 | 7,747 → 2,694 (−65 %) | 7,207 → 2,631 (−63 %) | 12,974 → 4,632 (−64 %) |
| `[0-9].*zq`, English | 16 | 750 → 601 (−20 %) | 735 → 649 (−12 %) | 1,192 → 1,048 (−12 %) |
| `[0-9].*zq`, English | 64 | 1,854 → 835 (−55 %) | 1,599 → 835 (−48 %) | 2,872 → 1,444 (−50 %) |
| `[0-9].*zq`, English | 256 | 6,270 → 1,771 (−72 %) | 5,055 → 1,579 (−69 %) | 9,592 → 3,028 (−68 %) |
| `[a-z]* the end`, English | 16 | 745 → 601 (−19 %) | 808 → 649 (−20 %) | 1,306 → 1,048 (−20 %) |
| `[a-z]* the end`, English | 64 | 2,572 → 991 (−61 %) | 2,509 → 990 (−61 %) | 4,488 → 1,744 (−61 %) |
| `[a-z]* the end`, English | 256 | 9,811 → 2,503 (−74 %) | 9,393 → 2,280 (−76 %) | 17,338 → 4,396 (−75 %) |
| `[a-z]57`, `5858…` | 16 | 1,158 → 1,007 (−13 %) | 1,119 → 984 (−12 %) | 1,872 → 1,658 (−11 %) |
| `[a-z]57`, `5858…` | 64 | 3,486 → 2,379 (−32 %) | 3,135 → 2,111 (−33 %) | 5,592 → 3,743 (−33 %) |
| `[a-z]57`, `5858…` | 256 | 12,798 → 7,520 (−41 %) | 11,199 → 6,281 (−44 %) | 20,472 → 11,407 (−44 %) |
| `[a-z]57`, `5888…` | 16 | 954 → 959 (+0.5 %) | 927 → 952 (+2.7 %) | 1,532 → 1,590 (+3.8 %) |
| `[a-z]57`, `5888…` | 64 | 2,670 → 2,149 (−20 %) | 2,367 → 1,951 (−18 %) | 4,232 → 3,415 (−19 %) |
| `[a-z]57`, `5888…` | 256 | 9,534 → 6,677 (−30 %) | 8,127 → 5,704 (−30 %) | 15,032 → 10,217 (−32 %) |
| `ax`, `acac…` | 16 | 10,140 → 10,314 (+1.7 %) | 11,979 → 12,106 (+1.1 %) | 18,088 → 18,425 (+1.9 %) |
| `ax`, `acac…` | 64 | 37,308 → 37,812 (+1.4 %) | 43,995 → 44,374 (+0.9 %) | 66,496 → 67,511 (+1.5 %) |
| `ax`, `acac…` | 256 | 145,980 → 147,732 (+1.2 %) | 172,059 → 173,398 (+0.8 %) | 260,128 → 263,735 (+1.4 %) |
| `ax`, `acccaccc…` | 16 | 5,848 → 5,890 (+0.7 %) | 6,875 → 6,890 (+0.2 %) | 10,420 → 10,489 (+0.7 %) |
| `ax`, `acccaccc…` | 64 | 20,140 → 20,176 (+0.2 %) | 23,579 → 23,550 (−0.1 %) | 35,824 → 35,867 (+0.1 %) |
| `ax`, `acccaccc…` | 256 | 77,308 → 77,296 (0.0 %) | 90,395 → 90,174 (−0.2 %) | 137,440 → 137,339 (−0.1 %) |
| `[a-z]привет`, Russian | 16 | 622 → 564 (−9.3 %) | 651 → 606 (−6.9 %) | 1,012 → 934 (−7.7 %) |
| `[a-z]привет`, Russian | 64 | 2,584 → 1,500 (−42 %) | 2,272 → 1,407 (−38 %) | 4,035 → 2,440 (−40 %) |
| `[a-z]привет`, Russian | 256 | 9,949 → 2,774 (−72 %) | 8,453 → 2,442 (−71 %) | 15,583 → 4,572 (−71 %) |
| `[a-z]日本`, Japanese | 16 | 709 → 601 (−15 %) | 711 → 649 (−8.7 %) | 1,137 → 1,048 (−7.8 %) |
| `[a-z]日本`, Japanese | 64 | 2,028 → 1,328 (−35 %) | 1,841 → 1,402 (−24 %) | 3,294 → 2,474 (−25 %) |
| `[a-z]日本`, Japanese | 256 | 7,109 → 3,568 (−50 %) | 6,082 → 3,667 (−40 %) | 11,419 → 6,907 (−40 %) |

The dearest of these rows on aarch64 and riscv64 is the known one, `5888…` at 16 bytes: the byte looked for is every
fourth of a short subject. In re2 and vim it takes 3.0 % more on aarch64 and 4.1 % on riscv64.

### Where the guess of the rare byte is wrong (bre)

Which byte of a literal is rare is a fixed guess at text. Here it is wrong: the subject is made of the byte looked for,
and the literal's first byte, which 1.2.4 looked for, is nowhere. In the first pattern `5` is at every place. In the second
the `5` and the `t` before it, which is tested next, are at every second place, so each of these places costs a call of
`memeq`.

| Pattern, subject | bytes | x86_64 | aarch64 | riscv64 |
|---|--:|---|---|---|
| `[a-z]e5`, `5555…` | 16 | 750 → 1,091 (+45 %) | 732 → 1,037 (+42 %) | 1,186 → 1,771 (+49 %) |
| `[a-z]e5`, `5555…` | 64 | 1,854 → 2,770 (+49 %) | 1,596 → 2,372 (+49 %) | 2,866 → 4,292 (+50 %) |
| `[a-z]e5`, `5555…` | 256 | 6,270 → 9,101 (+45 %) | 5,052 → 7,342 (+45 %) | 9,586 → 13,644 (+42 %) |
| `[a-z]et5`, `t5t5…` | 16 | 727 → 1,307 (+80 %) | 714 → 1,249 (+75 %) | 1,151 → 2,076 (+80 %) |
| `[a-z]et5`, `t5t5…` | 64 | 1,831 → 3,879 (+112 %) | 1,578 → 3,432 (+117 %) | 2,831 → 5,865 (+107 %) |
| `[a-z]et5`, `t5t5…` | 256 | 6,247 → 13,820 (+121 %) | 5,034 → 11,826 (+135 %) | 9,551 → 20,345 (+113 %) |

At 4,096 bytes on x86_64 it is +39 % and +121 %: the share does not grow with the length. re2 and vim are within 10 points
of bre. The skip guesses nothing; its dearest row is a first byte that comes back every 18 bytes, just past the 16 that are
walked: `xb` over an `x` and 17 `c`, 256 bytes, 24,045 → 25,215 (+4.9 %).

At other lengths (x86_64, these patterns, the three engines): from 16 to 256 bytes no row takes over 2 % more (`ax` over
`acac…`, where the skip has a byte or two to go). Below 16 the literal test has more to set up than it saves, about 60
instructions: up to 17 % on a search of 350 (`[0-9].*zq` at 2 bytes, and `[a-z]* the end` at 8, a subject as long as the
literal). A subject shorter than the literal takes 3 % less.

### Compiles, instructions (x86_64)

The rarest byte is picked at compile time, so a compile costs more for each byte of the literals it keeps. Of the patterns
of niyama's own bench, bre's `.*foo.*bar` (9,152 → 9,472, +3.5 %) and vim's `foo\zsbar\zebaz` (+3.4 %) are the dearest;
`needle`, which starts with its literal, takes what it took. `[a-z]* the end` takes 1.5 to 2.8 % more over the three engines,
one literal of 16 bytes 2.6 to 4.5 %, four of them 5.2 to 6.5 %, and eleven literals of 1 to 11 bytes 7.0 % (bre).

## v1.2.6 — the skip looks past anchors (instructions, 1.2.5 against 1.2.6)

**Date**: 2026-12-29
**Cyrius**: 6.8.6, both sides
**Host**: x86_64 Linux

`perf stat -e instructions:u`: one search a line over the 300,000 lines of § v1.2.1, less the same program without the
searches. The counts found are the same on both sides.

| Pattern | lines found | bre, millions | re2, millions |
|---|--:|---|---|
| `\<foo\>` (re2: `\bfoo\b`) | 0 | 10,832 → 1,574 (−85 %) | 11,900 → 1,594 (−87 %) |
| `\<fixture\>` (re2: `\bfixture\b`, longest) | 300,000 | 7,024 → 2,740 (−61 %) | 7,615 → 2,848 (−63 %) |
| `^fix` | 0 | 7,210 → 1,220 (−83 %) | 6,951 → 1,353 (−81 %) |
| `^line` | 300,000 | 2,116 → 1,791 (−15 %) | 2,242 → 1,969 (−12 %) |
| `foo` | 0 | 1,591 → 1,591 | |
| `fixture` | 300,000 | 2,649 → 2,649 | 2,793 → 2,793 |
| `line.*005` | 1,899 | 730 → 730 | |

re2's `\<foo\>` under `RE2_FLAG_GNU_ANCHORS` takes 1,621. GNU grep 3.12 takes 57 for the same line count: it reads the
file as one text.

niyama's own harnesses, the whole program, median of three:

| Harness | 1.2.5 → 1.2.6, millions |
|---|---|
| bre | 2,545.7 → 2,277.5 (−10.5 %) |
| re2 | 4,751.2 → 4,752.3 (+0.02 %) |
| pcre | 24,482.8 → 24,483.4 (0.00 %) |
| fuzzy | 12,969.5 → 12,969.5 |
| vim | 1,930.4 → 1,930.4 |

## v1.3.0 — the rules of each flavor (instructions, 1.2.6 against 1.3.0)

**Date**: 2026-12-30
**Cyrius**: 6.8.7, both sides
**Host**: x86_64 Linux

`perf stat -e instructions:u`, on a box shared with other builds. niyama's own harnesses, the whole program, median of
three:

| Harness | 1.2.6 → 1.3.0, millions |
|---|---|
| bre | 1,522.4 → 1,522.9 (+0.04 %) |
| re2 | 3,161.1 → 3,165.5 (+0.14 %) |
| pcre | 14,190.8 → 14,145.9 (−0.32 %) |
| fuzzy | 7,866.6 → 7,866.5 (0.00 %) |
| vim | 1,298.0 → 1,318.5 (+1.57 %) |

One pattern at a time, in instructions. A compile is 4,000 of them less 2,000, a search 600 less 300, both over the count.
The subject is an English line of 498 bytes, or a Russian one of 484. Nothing is found in either.

| Engine | Pattern | Compile | Search |
|---|---|---|---|
| bre | `[a-z]*@` | 6,116 → 6,146 (+0.5 %) | 27,211 → 27,194 (−0.1 %) |
| re2 | `foo` | 8,698 → 8,697 (0.0 %) | 33,113 → 33,113 (0.0 %) |
| re2 | `[a-z]+[@#]` | 12,390 → 12,744 (+2.9 %) | 423,709 → 423,713 (0.0 %) |
| re2 | `(\w*)*[9#]x` | 17,215 → 18,227 (+5.9 %) | 793,072 → 824,014 (+3.9 %) |
| re2 | `a{2,}` | 9,698 → 8,944 (−7.8 %) | 59,981 → 59,985 (0.0 %) |
| re2 | `[а-я]+[@#]`, Russian | 13,323 → 11,434 (−14 %) | 271,039 → 297,034 (+9.6 %) |
| re2 | `(?i)[а-я]+[@#]`, Russian | 14,191 → 17,711 (+25 %) | 271,039 → 297,034 (+9.6 %) |
| pcre | `(\w+) \1x` | 13,348 → 13,730 (+2.9 %) | 1,008,896 → 1,003,218 (−0.6 %) |
| pcre | `(?i)(\w+) \1x` | 13,849 → 14,231 (+2.8 %) | 1,017,464 → 1,028,610 (+1.1 %) |
| pcre | `(?:(a\|b\1)x)+z` | 12,040 → 12,995 (+7.9 %) | 571,780 → 568,302 (−0.6 %) |
| vim | `foo` | 3,338 → 3,377 (+1.2 %) | 33,193 → 33,219 (+0.1 %) |
| vim | `[a-z]\+[@#]` | 6,706 → 6,858 (+2.3 %) | 414,119 → 420,431 (+1.5 %) |
| vim | `\(\w*\)*[9#]x` | 12,341 → 12,831 (+4.0 %) | 760,135 → 810,425 (+6.6 %) |
| vim | `\<foo\>` | 4,644 → 4,777 (+2.9 %) | 54,765 → 55,575 (+1.5 %) |
| vim | `\<лис\>`, Russian | 4,844 → 4,977 (+2.7 %) | 154,905 → 379,832 (+145 %) |
| vim | `[а-я]\+[@#]`, Russian | 7,475 → 6,056 (−19 %) | 265,619 → 279,181 (+5.1 %) |

- **A compile looks at the body of each loop** to see whether it can match nothing. That is what the loops above pay for.
- **`\<` and `\>` in vim ask for the character on each side**, not for the byte. In Russian text no word began anywhere before;
  now each letter is looked up.
- **A bracket with characters past ASCII** looks through its ranges. The two answers are not the same: 1.2.6 went by bytes.
- What a pattern asks for that is none of this costs what it did.

## v1.3.1 — cyrius 6.8.8 and its optimized build (1.3.0 against 1.3.1, plain and optimized)

**Date**: 2027-01-01
**Cyrius**: 6.8.7 for 1.3.0, 6.8.8 for 1.3.1
**Host**: x86_64 Linux, one Zen 5 core

### Method

Three builds of each bench program: the tag 1.3.0 with its own pin, 1.3.1, and 1.3.1 with `CYRIUS_RELEASE=1`, which is what
`cyrius build --release` makes. They ran in turns, pinned to one fast core.

- **Instructions** of one call: `perf stat -e instructions:u` over 1,100 calls of the row less the same over 100. Three
  such measurements agree within 0.3 % for every row. Each figure has the call from the loop in it.
- **Times**: the median of 26 runs of `cyrius bench`'s own program, in two sessions. Other work ran on the machine. In
  two more sessions, on a busier one, every time was about twice as long, and the three builds stood to each other about
  as here.

The source of 1.3.1 has no part in this: 1.3.0's own source on 6.8.8 takes the same instructions within 0.6 %. It is the
compiler.

### The bench programs as a whole, millions of instructions

| Harness | 1.3.0, cyrius 6.8.7 | 1.3.1 | 1.3.1, optimized |
|---|--:|--:|--:|
| bre | 1,507.1 | 1,348.5 (−10.5 %) | 878.6 (−41.7 %) |
| re2 | 3,149.6 | 2,855.1 (−9.4 %) | 1,981.0 (−37.1 %) |
| pcre | 14,130.3 | 13,168.3 (−6.8 %) | 9,168.0 (−35.1 %) |
| fuzzy | 7,850.5 | 7,239.4 (−7.8 %) | 3,027.5 (−61.4 %) |
| vim | 1,302.6 | 1,195.0 (−8.3 %) | 797.2 (−38.8 %) |

### bre, one call

| Row | 1.3.0, cyrius 6.8.7 | 1.3.1 | 1.3.1, optimized | optimized, instructions |
|---|--:|--:|--:|--:|
| `bre_compile_literal` | 3,644 · 142 ns | 3,276 · 122 ns | 1,907 · 90 ns | −48 % |
| `bre_compile_dot_star` | 6,122 · 236 ns | 5,550 · 208 ns | 3,222 · 152 ns | −47 % |
| `bre_compile_quantifier` | 6,057 · 248 ns | 5,499 · 235 ns | 3,117 · 168 ns | −49 % |
| `bre_compile_group` | 5,078 · 210 ns | 4,621 · 196 ns | 2,776 · 158 ns | −45 % |
| `bre_search_literal_hit` | 9,641 · 334 ns | 8,829 · 326 ns | 5,696 · 200 ns | −41 % |
| `bre_search_literal_miss` | 1,887 · 68 ns | 1,667 · 61 ns | 1,077 · 36 ns | −43 % |
| `bre_search_dot_star` | 335,122 · 12.47 µs | 305,296 · 12.22 µs | 207,589 · 7.89 µs | −38 % |
| `bre_search_class` | 8,026 · 281 ns | 7,220 · 270 ns | 4,714 · 180 ns | −41 % |
| `bre_search_quantifier` | 5,721 · 202 ns | 5,079 · 194 ns | 3,317 · 130 ns | −42 % |
| `bre_search_anchored` | 4,080 · 142 ns | 3,625 · 134 ns | 2,332 · 92 ns | −43 % |
| `bre_search_group` | 59,920 · 1.89 µs | 52,668 · 1.81 µs | 33,097 · 1.30 µs | −45 % |
| `bre_search_long_line_8k` | 33,442 · 874 ns | 33,419 · 952 ns | 23,307 · 724 ns | −30 % |
| `bre_search_alternation` | 134,758 · 5.04 µs | 122,835 · 4.78 µs | 86,363 · 3.30 µs | −36 % |
| `bre_search_gnu_word` | 13,135 · 512 ns | 12,411 · 481 ns | 8,103 · 322 ns | −38 % |
| `bre_backref_doubled` | 121,749 · 3.54 µs | 101,094 · 3.04 µs | 67,936 · 2.44 µs | −44 % |
| `bre_backref_repeated_word` | 37,323 · 1.38 µs | 32,602 · 1.25 µs | 21,841 · 982 ns | −41 % |

### re2, one call

| Row | 1.3.0, cyrius 6.8.7 | 1.3.1 | 1.3.1, optimized | optimized, instructions |
|---|--:|--:|--:|--:|
| `re2_compile_literal` | 9,227 · 303 ns | 7,688 · 295 ns | 3,717 · 224 ns | −60 % |
| `re2_compile_alt` | 14,947 · 480 ns | 12,944 · 464 ns | 6,641 · 346 ns | −56 % |
| `re2_compile_email` | 17,689 · 734 ns | 15,528 · 660 ns | 8,850 · 499 ns | −50 % |
| `re2_search_literal` | 9,923 · 344 ns | 9,091 · 341 ns | 6,043 · 219 ns | −39 % |
| `re2_search_alt` | 152,347 · 5.48 µs | 139,491 · 5.37 µs | 102,662 · 3.97 µs | −33 % |
| `re2_search_class` | 120,410 · 4.71 µs | 111,135 · 4.65 µs | 79,287 · 3.25 µs | −34 % |
| `re2_search_email` | 31,722 · 1.26 µs | 29,054 · 1.24 µs | 20,557 · 849 ns | −35 % |
| `re2_dos_alt_explosion (200a)` | 1,213 · 36 ns | 1,187 · 35 ns | 846 · 27 ns | −30 % |
| `re2_dos_nested_star (200a)` | 1,213 · 35 ns | 1,187 · 34 ns | 846 · 26 ns | −30 % |
| `re2_dos_optional_chain (30a)` | 446,914 · 15.98 µs | 404,402 · 15.92 µs | 276,403 · 11.43 µs | −38 % |
| `re2_search_long_line_8k` | 33,410 · 853 ns | 33,384 · 854 ns | 23,275 · 714 ns | −30 % |
| `re2_search_alt_longest` | 213,674 · 7.43 µs | 192,263 · 7.20 µs | 134,335 · 5.48 µs | −37 % |

### pcre, one call

| Row | 1.3.0, cyrius 6.8.7 | 1.3.1 | 1.3.1, optimized | optimized, instructions |
|---|--:|--:|--:|--:|
| `pcre_compile_literal` | 9,179 · 318 ns | 7,639 · 361 ns | 3,754 · 248 ns | −59 % |
| `pcre_compile_email` | 17,641 · 710 ns | 15,490 · 718 ns | 8,935 · 521 ns | −49 % |
| `pcre_compile_backref` | 12,864 · 462 ns | 11,136 · 482 ns | 5,774 · 332 ns | −55 % |
| `pcre_compile_lookahead` | 9,774 · 328 ns | 8,210 · 367 ns | 4,110 · 249 ns | −58 % |
| `pcre_search_literal` | 86,745 · 2.61 µs | 70,063 · 2.15 µs | 43,862 · 1.83 µs | −49 % |
| `pcre_search_alt` | 167,595 · 5.78 µs | 148,355 · 5.00 µs | 98,451 · 4.55 µs | −41 % |
| `pcre_search_email` | 23,373 · 1.03 µs | 21,377 · 956 ns | 14,329 · 840 ns | −39 % |
| `pcre_backref` | 3,365 · 133 ns | 3,151 · 126 ns | 2,119 · 122 ns | −37 % |
| `pcre_lookahead` | 417,212 · 17.20 µs | 385,473 · 15.80 µs | 263,589 · 14.35 µs | −37 % |
| `pcre_neg_lookahead` | 3,465 · 137 ns | 3,245 · 128 ns | 2,160 · 105 ns | −38 % |
| `pcre_atomic` | 6,357 · 261 ns | 6,122 · 259 ns | 4,170 · 230 ns | −34 % |
| `pcre_named_captures` | 6,378 · 264 ns | 6,128 · 254 ns | 4,227 · 228 ns | −34 % |
| `pcre_dos_bounded (step_limit=50k)` | 6,485,167 · 299 µs | 6,299,461 · 278 µs | 4,610,140 · 269 µs | −29 % |

### fuzzy, one call

| Row | 1.3.0, cyrius 6.8.7 | 1.3.1 | 1.3.1, optimized | optimized, instructions |
|---|--:|--:|--:|--:|
| `fuzzy_compile_default` | 3,876 · 145 ns | 3,100 · 122 ns | 1,730 · 85 ns | −55 % |
| `fuzzy_compile_opts` | 3,868 · 138 ns | 3,092 · 121 ns | 1,729 · 83 ns | −55 % |
| `fuzzy_distance_short` ¹ | 2,731 · 85 ns | 2,552 · 110 ns | 1,102 · 58 ns | −60 % |
| `fuzzy_distance_long` | 13,984 · 430 ns | 13,055 · 420 ns | 5,197 · 270 ns | −63 % |
| `fuzzy_match` ¹ | 2,760 · 88 ns | 2,581 · 114 ns | 1,116 · 58 ns | −60 % |
| `fuzzy_search_short` | 15,485 · 531 ns | 14,469 · 508 ns | 5,910 · 336 ns | −62 % |
| `fuzzy_search_long_256B` | 154,163 · 5.48 µs | 144,405 · 5.20 µs | 57,811 · 3.37 µs | −63 % |
| `fuzzy_search_prefix` | 8,874 · 308 ns | 8,305 · 270 ns | 3,377 · 172 ns | −62 % |
| `fuzzy_case_insensitive` ¹ | 3,315 · 106 ns | 3,106 · 122 ns | 1,343 · 67 ns | −59 % |
| `fuzzy_medium_pattern_distance` | 81,859 · 3.00 µs | 76,897 · 2.96 µs | 29,880 · 1.89 µs | −63 % |

### vim, one call

| Row | 1.3.0, cyrius 6.8.7 | 1.3.1 | 1.3.1, optimized | optimized, instructions |
|---|--:|--:|--:|--:|
| `vim_compile_magic` | 4,395 · 192 ns | 4,035 · 178 ns | 2,380 · 136 ns | −46 % |
| `vim_compile_very_magic` | 4,302 · 188 ns | 3,935 · 174 ns | 2,318 · 136 ns | −46 % |
| `vim_compile_nomagic` | 4,383 · 195 ns | 4,016 · 185 ns | 2,376 · 149 ns | −46 % |
| `vim_compile_very_nomagic` | 4,376 · 194 ns | 4,016 · 193 ns | 2,375 · 156 ns | −46 % |
| `vim_compile_zs_ze` | 6,601 · 308 ns | 6,156 · 303 ns | 3,704 · 270 ns | −44 % |
| `vim_compile_posix` | 6,344 · 231 ns | 5,881 · 230 ns | 3,392 · 180 ns | −47 % |
| `vim_search_magic` | 16,876 · 570 ns | 15,423 · 568 ns | 10,738 · 444 ns | −36 % |
| `vim_search_very_magic` | 16,876 · 568 ns | 15,423 · 566 ns | 10,738 · 444 ns | −36 % |
| `vim_search_nomagic` | 16,876 · 570 ns | 15,423 · 568 ns | 10,738 · 442 ns | −36 % |
| `vim_search_very_nomagic` | 16,876 · 569 ns | 15,423 · 571 ns | 10,738 · 445 ns | −36 % |
| `vim_search_zs_ze` | 5,786 · 200 ns | 5,290 · 190 ns | 3,383 · 148 ns | −42 % |
| `vim_search_posix` | 6,292 · 220 ns | 5,747 · 214 ns | 3,809 · 163 ns | −39 % |
| `vim_search_word_bound` | 7,022 · 255 ns | 6,510 · 249 ns | 4,584 · 183 ns | −35 % |
| `vim_search_long_line_8k` | 33,408 · 848 ns | 33,385 · 949 ns | 23,276 · 712 ns | −30 % |
| `vim_search_utf8` | 12,544 · 477 ns | 11,557 · 467 ns | 8,019 · 366 ns | −36 % |

¹ These three take one of two times, and which one changes from one start of the same program to the next, in all three
builds: `fuzzy_distance_short` about 500 or 750 cycles in the first two, about 290 or 490 in the optimized one. So their
times say little; their instructions never move.

### The fixture of § v1.2.1, one search a line

Millions of instructions and CPU time for 300,000 lines, less the same program without the searches. The times are the
median of seven runs, in the quietest of three sessions. GNU grep is 3.12 with `-c`, the whole program, as a yardstick.

| Pattern | Engine | lines found | 1.3.0, cyrius 6.8.7 | 1.3.1 | 1.3.1, optimized | GNU grep |
|---|---|--:|--:|--:|--:|--:|
| `line.*005` | bre | 1,899 | 259 · 10.1 ms | 247 · 10.2 ms | 170 · 7.4 ms | 25 ms |
| `line.*005` | re2 | 1,899 | 257 · 10.3 ms | 244 · 10.2 ms | 168 · 7.1 ms |  |
| `line.*005` | pcre | 1,899 | 17,246 · 596 ms | 15,113 · 550 ms | 9,921 · 462 ms |  |
| `line.*005` | vim | 1,899 | 255 · 9.9 ms | 244 · 10.1 ms | 166 · 7.3 ms |  |
| `[0-9][0-9]5 of` | bre | 30,000 | 535 · 19.9 ms | 491 · 20.0 ms | 332 · 13.6 ms | 9.1 ms |
| `[0-9][0-9]5 of` | re2 | 30,000 | 551 · 20.8 ms | 506 · 20.6 ms | 349 · 14.5 ms |  |
| `[0-9][0-9]5 of` | pcre | 30,000 | 10,913 · 340 ms | 8,968 · 305 ms | 5,663 · 253 ms |  |
| `[0-9][0-9]5 of` | vim | 30,000 | 547 · 20.1 ms | 509 · 20.1 ms | 342 · 14.6 ms |  |
| `fixture` | bre | 300,000 | 1,539 · 52.2 ms | 1,375 · 53.0 ms | 871 · 33.7 ms | 5.9 ms |
| `fixture` | re2 | 300,000 | 1,603 · 57.1 ms | 1,434 · 53.5 ms | 941 · 37.2 ms |  |
| `fixture` | pcre | 300,000 | 4,407 · 136 ms | 3,594 · 121 ms | 2,254 · 103 ms |  |
| `fixture` | vim | 300,000 | 1,620 · 55.1 ms | 1,475 · 54.3 ms | 944 · 38.8 ms |  |
| `\<foo\>` | bre | 0 | 829 · 30.4 ms | 757 · 30.0 ms | 494 · 18.8 ms | 10 ms |
| `\bfoo\b` | re2 | 0 | 837 · 33.0 ms | 763 · 30.0 ms | 508 · 19.0 ms |  |
| `\bfoo\b` | pcre | 0 | 13,753 · 477 ms | 11,636 · 431 ms | 7,128 · 354 ms |  |
| `\<foo\>` | vim | 0 | 239 · 8.3 ms | 232 · 9.6 ms | 152 · 6.0 ms |  |
| `\(.\)\1ed` | bre | 300,000 | 10,689 · 386 ms | 8,896 · 275 ms | 5,960 · 217 ms | 495 ms |
| `(.)\1ed` | pcre | 300,000 | 12,086 · 518 ms | 10,548 · 404 ms | 7,105 · 333 ms |  |

pcre has no literal test, so it starts at every place of every line.

### Size, bytes

The whole library, nothing left out (`CYRIUS_DCE=0`), and a program that compiles and searches one pattern with one engine:

| | 1.3.0, cyrius 6.8.7 | 1.3.1 | 1.3.1, optimized |
|---|--:|--:|--:|
| the whole library | 549,280 | 545,168 | 483,728 (−12 %) |
| its code | 195,496 | 190,112 | 130,624 (−33 %) |
| its data, Unicode tables nearly all of it | 352,248 | 352,232 | 352,232 |
| a program with bre | 42,008 | 37,912 | 29,720 (−29 %) |
| with re2 | 126,616 | 122,520 | 110,232 (−13 %) |
| with pcre | 110,304 | 110,288 | 98,000 (−11 %) |
| with fuzzy | 66,728 | 66,728 | 62,632 (−6 %) |
| with vim | 81,848 | 81,848 | 69,560 (−15 %) |

The optimized build shrinks code, and the tables are the larger part of this library: bre, which has none, gains the
most. A file grows and shrinks by pages of 4,096 bytes.

### What a call of `memchr` costs

The literal search walks a byte at a time where that is cheaper than `memchr` (§ v1.2.5). Measured again: a call costs what 7 to 8
steps of the loop do in a plain build of 6.8.8, and 16 in an optimized one, where the loop is what got faster. The numbers in the
source (8, 12, 16, 24, 192) stay.
