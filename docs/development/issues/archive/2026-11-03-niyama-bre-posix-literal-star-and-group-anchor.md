# niyama `bre` misreads the POSIX-literal `*` (`^*`, `\(*a\)`) and a `^` that opens a group — RESOLVED (niyama 1.2.0)

**Status:** ✅ **RESOLVED** in niyama 1.2.0 (2026-12-05)
([ADR 0013](../../../adr/0013-bre-gnu-operators-backrefs-leftmost-longest.md) § 1). Originally verified OPEN 2026-11-03
against niyama 1.1.0 (8df7fb3), as folded into cyrius 6.7.18.
**Placement:** unpinned — niyama backlog. Fixed here and released as a niyama tag; cyrius then re-vendors the fold byte-identical from that tag.
**Discovered:** recorded by kriya at 1.6.x (kriya roadmap § Gated, M11) and never filed until 2026-11-03.
kriya has carried a workaround for it since then.
**Severity:** Medium for the two POSIX-defined cases (a wrong match and a wrong refusal). Low for the
implementation-defined `^` case.
**Affects:** `niyama_bre_compile`, niyama 1.1.0 and every cyrius that folds it (checked through 6.7.18).

## Summary

POSIX XBD 9.3.3: `*` is an ordinary character at the start of the RE, after an initial `^`, and after `\(`.
niyama gets the first right and the other two wrong:

```
bre '*a' on '*a':        match [0,2) '*a'        correct
bre '^*' on 'abc':       match [0,0) ''          POSIX: no match (the pattern is "a line starting with '*'")
bre '^*' on '*abc':      match [0,0) ''          POSIX: match [0,1) '*'
bre '\(*a\)' on '*a':    compile error 1         POSIX: match [0,2) '*a'
```

So `grep '^*'` matches every line, and `grep '\(*a\)'` is refused as a syntax error.

The related implementation-defined case (XBD 9.3.8: `^` after `\(` "may" be an anchor): GNU makes it an
anchor, so `x\(^a\)` matches nothing. niyama makes it a literal:

```
bre 'x\(^a\)' on 'x^a':  match [0,3) 'x^a'       GNU: no match
```

## Reproduction

`repros/2026-11-03-niyama-posix-gaps.cyr`, section `== POSIX-literal * and ^`.

## Proposed fix

- In the BRE parser, treat `*` as a literal when it follows an initial `^` or a `\(`, the same way it is
  already treated at the start of the pattern.
- For the `^`-in-group case, decide which behaviour niyama documents. GNU's (anchor) is what consumers'
  patterns expect.

## Consumer-side workaround

kriya `icase_bre_literal_stars` (`src/lib/icase.cyr`), used by `grep`, `nl -b p` and `find -regex`. Before
compiling, it escapes exactly the stars POSIX makes literal, and it hoists a `^` that opens the leading
groups. kriya deletes it when this lands. Another BRE consumer would have to copy it.

## Resolution (niyama 1.2.0)

As proposed, and with GNU's behaviour (glibc's, the one GNU sed and `grep -o` use) for the
implementation-defined cases. It is documented in ADR 0013 and the `bre.cyr` parser header:

- `^` is an anchor at the start of a branch: the pattern start, after `\(`, after `\|`. It is a literal
  elsewhere, so `^^a` is an anchor followed by a literal `^`.
- `$` is an anchor at the end and before `\)` / `\|`.
- An anchor takes no quantifier. At a branch start and right after an anchor, `*` `\+` `\?` are literals.

```
bre '^*' on 'abc': no match                bre '^*' on '*abc': match [0,1) '*'
bre '\(*a\)' on '*a': match [0,2) '*a'     bre '*a' on '*a': match [0,2) '*a'
bre 'x\(^a\)' on 'x^a': no match
```

Tests: `tests/bre.tcyr` § `start-context` (26 assertions: every case above, plus `\(^*\)`, `a\>*`, `b\|^a`,
`\(a$\)`, `a$\|b`). kriya's `icase_bre_literal_stars` can go once its cyrius carries 1.2.0.
