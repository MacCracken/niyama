# niyama `re2` reads `\<` and `\>` as the characters `<` and `>`, so `grep -E '\<foo\>'` silently matches the wrong lines — RESOLVED (niyama 1.2.6)

**Status:** **RESOLVED** in niyama 1.2.6 (2026-12-29), with proposed fix 1
([ADR 0015](../../../adr/0015-gnu-anchors-in-re2-and-lifted-bre-limits.md) § 1). **The caller has to pass the flag:**
`niyama_re2_compile_opts(pat, RE2_FLAG_GNU_ANCHORS)`, and for `grep -E` `RE2_FLAG_LONGEST + RE2_FLAG_GNU_ANCHORS`. The
repro passes no flag, so it prints what it did; the four lines below, with the flag, are rows of
`re2-gnu-anchors` in `tests/re2.tcyr`. Proposed fix 2, refusing the four without the flag, stays 1.3.0's item 2 in the
roadmap. Originally verified OPEN 2026-12-24 against niyama
1.2.3, as folded into cyrius 6.7.24, and again 2026-12-29 on 1.2.5.
**Placement:** unpinned. It touches 1.3.0 item 2 ("reject unsupported escapes"), which would change the answer to an error; see below.
**Discovered:** kriya 1.9.4, by a differential run of `kriya grep` against GNU grep 3.12 (`scripts/difffuzz-grep.py` in kriya).
**Severity:** High: a silent wrong answer, not an error. The BRE side of the same gap was fixed in 1.2.0 (ADR 0013).
**Affects:** `niyama_re2_compile` / `niyama_re2_compile_opts`, every version checked (1.1.0, 1.2.3).

## Summary

GNU's `\<` (start of a word) and `\>` (end of a word) are operators in ERE as well as in BRE. RE2's own syntax
has neither, and `niyama_re2_compile` takes any escaped byte it does not know as that byte:

```
re2 '\<foo' on 'a foo': no match         re2 '\<foo' on 'a <foo': match [2,6)
re2 'foo\>' on 'foo b': no match         re2 'foo\>' on 'foo> b': match [0,4)
re2 '\bfoo' on 'a foo': match [2,5)
```

kriya compiles `grep -E` and `find -regextype posix-extended` with this engine. On the four lines `a foo`,
`a <foo`, `foo b`, `foo> b`, `grep -nE '\<foo'` prints line 2 where GNU prints all four.

## Reproduction

Section `== ERE word anchors` of the repro, from the repo root:

```sh
cyrius build docs/development/issues/archive/repros/2026-12-24-niyama-ere-word-anchors-and-budget.cyr /tmp/ny && /tmp/ny
```

## Proposed fix

1. **An option**, beside `RE2_FLAG_LONGEST`: a flag under which `\<`, `\>`, `` \` `` and `\'` have GNU's meaning.
   The BRE engine already has all four as zero-width opcodes. RE2's syntax stays what it is for everyone else,
   and kriya passes the flag with the one it already passes.
2. **Refuse them** without the flag, which is 1.3.0's item 2. That alone ends the silent answer, and leaves
   `grep -E '\<foo\>'`, an everyday pattern, refused.

## Consumer-side workaround

None in kriya. `\b` is not a rewrite for it: `\<` asserts that a word STARTS here, `\b` that one starts or ends.
