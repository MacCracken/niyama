# niyama `bre` and `re2` pick the leftmost-FIRST match, where POSIX requires leftmost-LONGEST — RESOLVED (niyama 1.2.0)

**Status:** ✅ **RESOLVED** in niyama 1.2.0 (2026-12-05) — the overall extent; POSIX sub-match extents remain
the issue's "second step" (roadmap § Maintenance)
([ADR 0013](../../../adr/0013-bre-gnu-operators-backrefs-leftmost-longest.md) § 3). Originally verified OPEN 2026-11-03
against niyama 1.1.0 (8df7fb3), as folded into cyrius 6.7.18.
**Placement:** unpinned — niyama backlog. Fixed here and released as a niyama tag; cyrius then re-vendors the fold byte-identical from that tag.
**Discovered:** recorded by kriya at 1.6.14 (kriya roadmap § Gated, M11) and never filed until 2026-11-03.
**Severity:** Medium. Line selection is right. The *extent* of a match is wrong wherever an alternative or a
repetition could match a shorter string first. That is what `grep -o`, a substitution, or a group extent
reports.
**Affects:** `niyama_bre_*` and `niyama_re2_*` match extents (`group_start` / `group_end`), in
niyama 1.1.0 and every cyrius that folds it (checked through 6.7.18).

## Summary

POSIX (XBD 9.1) requires the match that begins earliest and, among those, the longest. GNU grep, sed and
awk implement that rule. niyama's Pike VM stops at the first thread, by priority, that accepts:

```
re2 'a|ab' on 'ab':            match [0,1) 'a'     POSIX: 'ab'
re2 'x*|b' on 'b':             match [0,0) ''      POSIX: 'b'
bre 'a*\(ab\)*' on 'ab':       match [0,1) 'a'     POSIX: 'ab'
```

Measured through kriya against GNU grep 3.12: `printf 'ab\n' | grep -oE 'a|ab'` prints `ab` under GNU and
`a` under kriya. `grep -oE 'x*|b'` drops the `b` entirely, because the empty alternative wins first at
offset 0.

## Reproduction

`repros/2026-11-03-niyama-posix-gaps.cyr`, section `== leftmost-longest`.

## Proposed fix

- **bre:** leftmost-longest always. niyama_bre's documented identity is "POSIX BRE" (niyama ADR 0009 §
  Resolved questions), and POSIX defines the rule for BRE. A Pike VM can do this in the same pass: keep
  running after the first accept until every thread that started at the leftmost accepting offset has died,
  and keep the longest accept. Starts are not mixed, so the cost stays linear.
- **re2:** an opt-in longest-match mode, as Google RE2's `longest_match` option. ERE consumers (kriya `grep
  -E`, `find -regextype posix-extended`) set it, and RE2-flavour consumers keep leftmost-first.
- Sub-match extents under POSIX rules (the "subexpression leftmost-longest" refinement) are a second step.
  The overall extent is what consumers need first.

## Consumer-side workaround

None that is correct. kriya's `grep -x` / `-w` line selection is unaffected because it builds the anchors into
the pattern. kriya's `smoke-grep.sh` records `-oE 'a|ab'` as a known gap, which flips when this lands.

## Resolution (niyama 1.2.0)

As proposed:

- **bre is leftmost-longest, always**, for `match` and `search` and on both of its matchers. It runs in the
  same single Pike pass as the search fix, and stays linear. A MATCH becomes the best if it starts earlier,
  or starts the same and ends later. Threads run on until every thread that could still beat it has died,
  and a thread that started after the best is dropped. The invariant it relies on is architecture note 005.
- **re2 gains an opt-in mode**: `niyama_re2_compile_opts(pat, RE2_FLAG_LONGEST)`, Google RE2's
  `longest_match`. An unknown flag bit is `RE2_E_INVALID_FLAGS = 9`. `niyama_re2_compile` stays leftmost-first.

```
re2 'a|ab' on 'ab', RE2_FLAG_LONGEST: match [0,2) 'ab'     (default: [0,1) 'a', unchanged)
re2 'x*|b' on 'b',  RE2_FLAG_LONGEST: match [0,1) 'b'      (default: [0,0) '', unchanged)
bre 'a*\(ab\)*' on 'ab':              match [0,2) 'ab'
```

The repro calls `niyama_re2_compile`, so its two re2 lines still print the leftmost-first answers. kriya's
`grep -E` and `find -regextype posix-extended` should compile with `RE2_FLAG_LONGEST`, after which
`smoke-grep.sh`'s `-oE 'a|ab'` gap flips. Tests: `tests/bre.tcyr` § `leftmost-longest`, `tests/re2.tcyr` §
`re2-longest`.

Not done here: group extents among equal-length matches are the first in priority order, not POSIX's
subexpression rule. The issue named that as the second step, and it is a roadmap § Maintenance slot.
