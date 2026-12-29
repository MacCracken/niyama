# niyama `bre` charges its step budget for a backreference compare it does not make, so `\(.\{20,\}\)\1` gives up on a 3,000-byte line after 0.3 s — RESOLVED (niyama 1.2.6)

**Status:** **RESOLVED** in niyama 1.2.6 (2026-12-29), with both halves of the proposed fix
([ADR 0015](../../../adr/0015-gnu-anchors-in-re2-and-lifted-bre-limits.md) § 3). The repro prints 589,956, 2,429,206
and 9,857,706 steps. At 100,000,000 a 6,000-byte line is answered; the walk is quadratic, so a line past about 6,300 bytes
still gives up (10,000 bytes need 249 million). Originally verified OPEN 2026-12-24 against niyama
1.2.3, as folded into cyrius 6.7.24, and again 2026-12-29 on 1.2.5.
**Placement:** unpinned — niyama backlog.
**Discovered:** kriya 1.9.4, measuring which budget `grep` needs.
**Severity:** Low: the answer is `BRE_E_STEP_LIMIT`, an error the caller can report, never a wrong match.
**Affects:** the backreference matcher (`_bre_bt_run`, opcode `BRE_OP_BACKREF`), 1.2.1 and later.

## Summary

Since 1.2.1 a backreference costs one step per 32 bytes of the group, so that the budget bounds time. The
charge is made before the test that the group still fits in the subject, and at the group's whole length even
when the first byte differs. In "find a long repeat" patterns nearly every attempt fails one of those two ways:

```
bre '\(.\{20,\}\)\1' over 500 bytes: search -1, steps 1185341
bre '\(.\{20,\}\)\1' over 1000 bytes: search -1, steps 7412921
bre '\(.\{20,\}\)\1' over 2000 bytes: search -1, steps 50622024
```

At 2,000 bytes the charge is about n³ / 192 = 42 million of the 50.6 million steps, and seven eighths of it is
for groups too long to fit in what is left of the line. The default budget of 1,000,000 is gone before 500 bytes.
At kriya's 100,000,000 a 3,000-byte line gives up in 0.29 s and a 10,000-byte line in 0.16 s, where the same
budget spent on ordinary steps lasts 2.3 to 3.6 s. GNU grep 3.12 answers those lines in 0.33 s and 4.3 s.

## Reproduction

Section `== the budget charges a compare that is not made` of the repro, from the repo root:

```sh
cyrius build docs/development/issues/archive/repros/2026-12-24-niyama-ere-word-anchors-and-budget.cyr /tmp/ny && /tmp/ny
```

## Proposed fix

Charge inside `if (pos + gl <= input_len)`, and by the bytes the compare read: `_bre_bytes_eq` would have to
return how far it got. The first half alone removes seven eighths of the charge here. The case 1.2.1 fixed,
`\(a*\)b.*\1c`, compares whole groups, so it keeps its charge.

## Consumer-side workaround

kriya raises the limit to 100,000,000 (`src/lib/bre.cyr`), and reports a search that still gives up.
