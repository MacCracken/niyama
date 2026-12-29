# niyama `bre` backreferences: ADR 0009 closed them for want of a consumer — kriya's POSIX `grep` is one — RESOLVED (niyama 1.2.0)

**Status:** ✅ **RESOLVED** in niyama 1.2.0 (2026-12-05) — Option A for bre, as proposed
([ADR 0013](../../../adr/0013-bre-gnu-operators-backrefs-leftmost-longest.md) § 2). ADR 0009's bre half is superseded
and carries a dated note that kriya is the consumer it said did not exist. Originally verified OPEN 2026-11-03 against
niyama 1.1.0 (8df7fb3), as folded into cyrius 6.7.18.
**Placement:** unpinned — niyama backlog. Fixed here and released as a niyama tag; cyrius then re-vendors the fold byte-identical from that tag.
**Discovered:** kriya has refused BRE backreferences since `grep` shipped (0.6.0, 2026-05-17), twelve days
after ADR 0009 (2026-05-05). Recorded only in kriya's roadmap (§ Gated, M11) until this filing.
**Severity:** Medium. A POSIX-required feature is missing in a shipping POSIX utility. The failure is loud
(exit 2), not silent.
**Affects:** `niyama_bre_compile` (`BRE_E_BACKREF_UNSUPPORTED = 2`), niyama 1.1.0 and every cyrius that folds it (checked through 6.7.18).

## Summary

POSIX XBD 9.3.6 makes `\1`–`\9` part of the BRE grammar, and POSIX `grep`, `sed`, `expr` and `nl -b p` take
BREs. niyama ADR 0009 chose "bre — permanently out of scope for v1.0 *and* post-fold". Its first reason is:

> 1. No identified bre consumer with a hard backref need.

kriya is that consumer. Its `grep` (POSIX `grep`), `nl -b pBRE` and `find -regex` all compile through
`niyama_bre`, and each refuses a backreference:

```
bre '\(a\)\1' on 'aa': compile error 2        GNU grep 3.12: printf 'aa\n' | grep -c '\(a\)\1'  →  1
```

`kriya grep '\(a\)\1'` exits 2 with *bad pattern*, where every Linux grep matches. kriya's own ADR 0005 had
promised backreferences "are honored", which is untrue today.

## Reproduction

`repros/2026-11-03-niyama-posix-gaps.cyr`, section `== BRE backreference`.

## The ADR's alternative does not fit this consumer

ADR 0009's documented path is "Direct `niyama_bre` users wanting backref migrate to `niyama_pcre` with the
equivalent pattern — POSIX BRE → PCRE pattern translation is mechanical for backref". For a POSIX utility
that translation is not semantics-preserving:

- PCRE is leftmost-first, while POSIX is leftmost-longest (see
  `2026-11-03-niyama-leftmost-first-not-posix-leftmost-longest.md`).
- PCRE is backtracking, so the utility loses its linear-time path for every pattern that contains a
  backreference, including on untrusted input.
- The BRE quirks (the literal `*` rules, `\{m,n\}`, bracket expressions, `[[:class:]]`) all need
  re-translating.

## Proposed fix

ADR 0009 already lays out the choices:

1. **Option A for bre**: a backtracking fallback with a step limit, only when the pattern contains `\N`. That
   is the containment design ADR 0009 § Containment wrote for vim. Patterns with no backreference keep the
   Pike path, so linear-time is lost only where POSIX semantics need it.
2. If niyama keeps bre's "linear-time only" identity, a **POSIX-BRE-with-backref mode** in another engine.
   That means `niyama_pcre` with POSIX syntax and leftmost-longest, not a consumer-side pattern translator.

Either way, the ADR's premise ("no identified consumer") should be updated.

## Consumer-side workaround

The loud refusal (exit 2, *bad pattern*) is kriya's current behaviour, and it is the correct failure until
one of the above lands. kriya's roadmap M11 now points here.

## Resolution (niyama 1.2.0)

Option A:

- A pattern containing `\1`–`\9` (new opcode `BRE_OP_BACKREF = 16`) sets a flag in its NFA. Every call checks
  the flag once and runs that pattern on a depth-first backtracker over an explicit stack, the shape of pcre's
  (ADR 0012).
- Every other pattern stays on the Pike VM, so linear time is lost only where a backreference needs it.
- The backtracker is **leftmost-longest**, like the rest of bre, so `\(a\|ab\)\1` on `abab` matches `abab`.

Bounds and errors, mirroring pcre:

- `niyama_bre_set_step_limit(n)` sets the budget (default 1,000,000, per call), and
  `niyama_bre_last_step_count()` reports what a call used.
- An exhausted budget or stack fails closed: no match, and `niyama_bre_last_error()` returns
  `BRE_E_STEP_LIMIT = 6`.
- A backreference to a group not closed earlier in its branch is the compile error `BRE_E_BAD_BACKREF = 5`.
  That covers `\2` with one group, `\(a\1\)`, and `\(x\)\|y\1` (glibc's rule).
- A group that did not take part fails the backreference.
- `BRE_E_BACKREF_UNSUPPORTED = 2` is reserved and never emitted.

```
bre '\(a\)\1' on 'aa': match [0,2) 'aa'
```

Tests: `tests/bre.tcyr` § `backrefs`, `backref-errors`, `backref-step-limit`. The fuzz harness checks the
backtracker against the Pike VM on equivalent patterns.

Against GNU sed 4.10, 9,000 backreference-heavy cases differ in 10 cases from 4 patterns. Each pattern
references a group repeated with a nullable body, where POSIX's null-repetition rule applies (XBD 9.3.6). niyama
lets an extra empty iteration match, and glibc is itself inconsistent there. That is recorded as open work with
POSIX sub-match extents (roadmap § Maintenance).

kriya's ADR 0005 promise ("honored") holds once its cyrius carries 1.2.0, and its roadmap M11 item can close.
