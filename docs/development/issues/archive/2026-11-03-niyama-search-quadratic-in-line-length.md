# niyama `bre` / `re2` search is quadratic in line length: one 8 KB line takes 7 s — RESOLVED (niyama 1.2.0)

**Status:** ✅ **RESOLVED** in niyama 1.2.0 (2026-12-05), with both proposed fixes
([ADR 0013](../../../adr/0013-bre-gnu-operators-backrefs-leftmost-longest.md) § 4). Listed under **Security** in the
CHANGELOG: re2's linear-time contract is a DoS property. Originally verified OPEN 2026-11-03 against niyama 1.1.0
(8df7fb3), as folded into cyrius 6.7.18.
**Placement:** unpinned — niyama backlog. Fixed here and released as a niyama tag; cyrius then re-vendors the fold byte-identical from that tag.
**Discovered:** 2026-11-03 by kriya (coreutils-equivalent), filing the `grep` speed gap it had recorded only
in its own roadmap since 1.6.x (kriya roadmap 1.9.2). ⚠ kriya is a niyama consumer through the cyrius fold
(`grep`, `find -regex` and `nl -b p` use `niyama_bre` / `niyama_re2`), but it is not in CLAUDE.md §
Consumers, which is part of why none of these five gaps reached this repo before.
**Severity:** High. `niyama_re2`'s stated guarantee is linear time on untrusted input (niyama ADR 0003), and
the search entry points break it. That is the property daimon relies on: CLAUDE.md § Consumers lists re2 for
"DoS-safe pattern gates on untrusted input". A consumer that runs a pattern over untrusted text (kriya `grep`, `find
-regex`, `nl -b p`) can be held for seconds per line by an attacker. The match result is correct; only the
time is wrong.
**Affects:** `niyama_bre_search_at` / `niyama_bre_search` and `niyama_re2_search_at` / `niyama_re2_search`,
in niyama 1.1.0 and every cyrius that folds it (checked at 6.6.20, 6.7.9 and 6.7.18).

## Summary

Searching one line of length L costs O(L²·m), not O(L·m). Each doubling of the line quadruples the time,
in both engines:

| pattern `a.*b` over n × `a` (no match) | n = 2,000 | n = 4,000 | n = 8,000 |
|---|---|---|---|
| `niyama_bre_search_at` | 427 ms | 1,710 ms | 6,850 ms |
| `niyama_re2_search_at` | 439 ms | 1,752 ms | 7,019 ms |

On ordinary text the same cost shows up as a constant factor. Over a 15.9 MB fixture of 300,000 lines,
calling `niyama_bre_search_at` once per line, as a grep does, takes:

| pattern | niyama (direct loop) | kriya `grep -c` | GNU grep 3.12 `-c` |
|---|---|---|---|
| `line.*005` | 6,059 ms | 6,149 ms | 40 ms (~150×) |
| `[0-9][0-9]5 of` | 2,978 ms | 3,069 ms | 14 ms (~210×) |
| `fixture` (literal) | 1,365 ms | 120 ms (kriya's own byte scanner, not niyama) | 10 ms |

The niyama-only loop and kriya's `grep` agree, so the cost is all in the engine.

## Reproduction

`repros/2026-11-03-niyama-search-quadratic.cyr` prints the first table:

```sh
cyrius build docs/development/issues/archive/repros/2026-11-03-niyama-search-quadratic.cyr /tmp/nq && /tmp/nq
```

Fixture for the second table: `python3 -c "print('\n'.join('line %06d of the fixture text, padded out a little' % i for i in range(1, 300001)))" > fx.txt`.

## Root cause

Visible in the code. `niyama_bre_search_at` (`src/bre.cyr:946`) and `niyama_re2_search_at` (`src/re2.cyr:1441`) are both

```
var i = from;
while (i <= len) {
    var r = _bre_pike_run(nfa, s, len, i);   # _re2_pike_run in re2
    if (r >= 0) { return i; }
    i = i + 1;
}
```

They restart a full Pike simulation at every start offset, and each run may scan to the end of the line.
The per-run cost is linear, as a Pike VM's should be. The quadratic factor is the outer loop.

## Proposed fix

- **One unanchored pass.** A Thompson/Pike search adds a new thread for the start state at every input step,
  at the lowest priority, and stops once the leftmost match is decided. That is O(L·m) for the whole line,
  and it is how RE2 and GNU's DFA search. Report the match start from the thread's saved start, as
  `group_start(0)` already does. This matters most for re2, whose ADR 0003 guarantee depends on it.
- **A literal prefilter** (optional, a further constant factor): `memchr` for a required leading byte, or a
  short required literal, before starting threads.

## Consumer-side workaround

kriya routes a pattern with no metacharacters to its own byte scanner, which is the 120 ms row above. There
is no workaround for a real regex, and kriya's `smoke-grep.sh` pins only the literal path under its memory
cap. kriya's roadmap 1.9.2 now points here.

## Resolution (niyama 1.2.0)

- **One unanchored pass**, as proposed. A thread for the program start is seeded at each step, behind every
  live thread, and seeding stops once the leftmost match is decided. The match start is the thread's save
  slot 0. Architecture note 005 records the invariant it depends on: thread order is start order. re2 seeds
  on codepoint boundaries.
- **A literal prefilter.** When the program begins with a literal byte, a search with no live thread skips
  to that byte's next occurrence, and plants no seed at any other byte.
- **Fewer save copies.** A thread now carries only the save slots its pattern uses: 2 per group plus group 0,
  instead of all 20.

The repro now prints:

| pattern `a.*b` over n × `a` (no match) | n = 2,000 | n = 4,000 | n = 8,000 |
|---|---|---|---|
| `niyama_bre_search_at` | 0 ms | 1 ms | 1 ms |
| `niyama_re2_search_at` | 0 ms | 1 ms | 1 ms |

The fixture loop below calls `niyama_<engine>_search_at` once per line, same host and toolchain, one run each:

| pattern | bre 1.1.0 | bre 1.2.0 | re2 1.1.0 | re2 1.2.0 | GNU grep 3.12 (from this issue) |
|---|---|---|---|---|---|
| `line.*005` | 6,133 ms | 1,389 ms | 6,301 ms | 1,498 ms | 40 ms |
| `[0-9][0-9]5 of` | 3,014 ms | 889 ms | 3,160 ms | 1,095 ms | 14 ms |
| `fixture` (literal) | 1,382 ms | 205 ms | 1,378 ms | 212 ms | 10 ms |

The remaining gap to GNU grep is per-thread work, not the algorithm. A required-literal prefilter or a DFA
are the next steps, tracked in roadmap § Maintenance. vim's search has the same per-offset loop and is tracked
there too.

Regression guards:

- `tests/bre.tcyr` § `single-pass-search` and `tests/re2.tcyr` § `re2-single-pass-search` run 20,000-byte
  subjects. The quadratic engine would take about 45 s on them.
- The fuzz differentials check the single pass against the per-offset answer.
- The bench rows `*_search_long_line_8k` measure 1.05 ms (bre) and 1.17 ms (re2).
