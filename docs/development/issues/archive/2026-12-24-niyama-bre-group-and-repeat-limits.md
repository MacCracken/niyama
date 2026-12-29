# niyama `bre` refuses a tenth group, a repeat above 1,000 and `x\{0\}*`, which POSIX and GNU take — RESOLVED (niyama 1.2.6)

**Status:** **RESOLVED** in niyama 1.2.6 (2026-12-29), all three
([ADR 0015](../../../adr/0015-gnu-anchors-in-re2-and-lifted-bre-limits.md) § 2): a group past the ninth only groups,
the ceiling of a count is glibc's 32,767, and `x\{0\}*` is empty. What is left of the second: a program has 4,096
instructions, so `a\{4000\}` compiles and `a\{5000\}` is `BRE_E_TOO_LARGE`. Originally verified OPEN 2026-12-24 against niyama
1.2.3, as folded into cyrius 6.7.24, and again 2026-12-29 on 1.2.5.
**Placement:** unpinned — niyama backlog.
**Discovered:** kriya 1.9.5, when its `grep -E` moved from `re2` to `bre` behind its own translator.
**Severity:** Low: each is refused at compile time, never a wrong match.
**Affects:** `niyama_bre_compile`.

## Summary

```
bre '\(a\)*\(b\)*\(c\)*\(d\)*\(e\)*\(f\)*\(g\)*\(h\)*\(i\)*\(j\)*' on 'abcdefghij': refused
bre 'a\{1001\}' on 'a': refused
bre 'x\{0\}*' on 'x': refused
```

1. **Ten groups.** POSIX numbers only nine for back-references, and puts no limit on how many a pattern has. GNU grep 3.12 matches
   the line above.
2. **A repeat above 1,000.** `RE_DUP_MAX` is at least 255 in POSIX; glibc's is 32,767.
3. **A repetition of something repeated zero times.** It is redundant and defined for a BRE, and matches the empty string. `x\{0\}`
   alone is taken.

## Reproduction

```sh
cyrius build docs/development/issues/archive/repros/2026-12-24-niyama-bre-group-and-repeat-limits.cyr /tmp/ny && /tmp/ny
```

## Proposed fix

For the first, a group past the ninth that only groups (its text is not reported by `group_start`, and no `\N` can name it), or a
non-capturing spelling a caller can choose. For the third, compile the inner item to nothing and drop the outer repeat.

## Consumer-side workaround

kriya writes a group out only when it is repeated, holds a `|` or is referred to, renumbering the references (`src/lib/regex.cyr`). A
pattern that still needs more than nine goes to `re2`, which reads UTF-8 where `grep` works in bytes, so its subject has 0xff for every
byte that is not ASCII. Without the limit, `re2` would not be needed there at all.
