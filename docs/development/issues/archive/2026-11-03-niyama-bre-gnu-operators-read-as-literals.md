# niyama `bre` reads `\+ \? \| \w \W \s \S \b \B` as literal characters, so a GNU-style pattern silently matches the wrong lines — RESOLVED (niyama 1.2.0)

**Status:** ✅ **RESOLVED** in niyama 1.2.0 (2026-12-05) — fix 1, the GNU meanings, always on
([ADR 0013](../../../adr/0013-bre-gnu-operators-backrefs-leftmost-longest.md) § 1). Originally verified OPEN
2026-11-03 against niyama 1.1.0 (8df7fb3), as folded into cyrius 6.7.18.
**Placement:** unpinned — niyama backlog. Fixed here and released as a niyama tag; cyrius then re-vendors the fold byte-identical from that tag.
**Discovered:** recorded by kriya at 1.6.x (kriya roadmap § Gated, M11) and never filed until 2026-11-03.
**Severity:** High: a silent wrong answer, not an error. `grep -c 'a\+b'` counts the lines containing `a+b`.
**Affects:** `niyama_bre_compile`, niyama 1.1.0 and every cyrius that folds it (checked through 6.7.18).

## Summary

POSIX leaves `\` before an ordinary character undefined. GNU BRE, which every Linux `grep`, `sed` and `find
-regex` user writes, defines these escapes as operators:

- `\+` one or more, `\?` zero or one, `\|` alternation;
- `\w` / `\W` word / non-word character, `\s` / `\S` whitespace / non-whitespace;
- `\b` / `\B` word boundary / not a word boundary.

`niyama_bre_compile` accepts all nine with no error, and then matches the escaped character literally:

```
bre 'a\+b' on 'aab': no match            bre 'a\+b' on 'a+b': match [0,3) 'a+b'
bre 'a\?b' on 'b': no match              bre 'a\?b' on 'a?b': match [0,3) 'a?b'
bre 'a\|x' on 'x': no match              bre 'a\|x' on 'a|x': match [0,3) 'a|x'
bre '\w' on 'a': no match                bre '\w' on 'w': match [0,1) 'w'
bre '\W' on ' ': no match                bre '\s' on ' ': no match
bre '\S' on 'a': no match                bre 'o\B' on 'foo': no match
bre '\bfoo' on 'foo bar': no match       bre '\bfoo' on 'bfoo': match [0,4) 'bfoo'
```

So the user gets the opposite of what they wrote, at exit 0. Measured through kriya against GNU grep 3.12
on the lines `aab`, `ab`, `foo bar`, `x`: `kriya grep -c` gives **0** for every pattern, where GNU gives
`a\+b` 2, `a\?b` 3, `a\|x` 4, `\w` 4 and `\bfoo` 1.

## Reproduction

`repros/2026-11-03-niyama-posix-gaps.cyr`, section `== GNU BRE operators`:

```sh
cyrius build docs/development/issues/archive/repros/2026-11-03-niyama-posix-gaps.cyr /tmp/ny && /tmp/ny
```

## Proposed fix

Either fix ends the silent wrong answer.

1. **Implement the GNU meanings.** `\+ \? \|` are new quantifier and alternation operators on the existing
   Pike program. `\w \W \s \S` are classes (`[[:alnum:]_]`, `[[:space:]]` and their complements), which
   `posix_classes` already has. `\b \B` are zero-width assertions, the same shape as `^` / `$`. If GNU
   behaviour should be opt-in, put it behind a `niyama_bre_compile_opts` flag (review A2 already proposes
   `_compile_opts` for bre).
2. **Refuse them.** Return a compile error, for example a new `BRE_E_GNU_EXTENSION`, rather than reading
   them as literals.

Today's behaviour, accepting the pattern and matching something else, is the one outcome a consumer cannot
detect.

## Consumer-side workaround

kriya `nl -b pBRE` refuses these escapes before compiling (`src/cmd/nl.cyr` `_nl_rx_unsupported`). kriya
`grep` and `find -regex` do not yet, and give the wrong count above. kriya will lift `nl`'s refusal into a
shared check for all three. That stops the silent answer, but leaves GNU-written patterns refused instead of
working.

## Resolution (niyama 1.2.0)

Fix 1, implemented and always on (the maintainer chose it over refusing and over an opt-in flag):

- `\+` `\?` compile as `\{1,\}` / `\{0,1\}`, and `\|` as alternation (an empty branch matches the empty string).
- `\w` `\W` `\s` `\S` are one shared bitmap per kind (`[[:alnum:]_]`, `[[:space:]]`) and its complement.
- `\b` `\B` are new zero-width opcodes (`BRE_OP_WORDB = 12`, `BRE_OP_NWORDB = 13`).
- The rest of GNU's escape set came along, so none stays a silent literal: `` \` `` and `\'` (start / end of
  subject, opcodes 14 / 15), `\{,n\}`, and stacked quantifiers (`a**`). `\d` stays `d`, as GNU reads it.

The repro's section now prints the GNU answers:

```
bre 'a\+b' on 'aab': match [0,3) 'aab'        bre 'a\+b' on 'a+b': no match
bre 'a\?b' on 'b': match [0,1) 'b'            bre 'a\?b' on 'a?b': match [2,3) 'b'
bre 'a\|x' on 'x': match [0,1) 'x'            bre 'a\|x' on 'a|x': match [0,1) 'a'
bre '\w' on 'a': match [0,1) 'a'              bre '\W' on ' ': match [0,1) ' '
bre '\s' on ' ': match [0,1) ' '              bre '\S' on 'a': match [0,1) 'a'
bre '\bfoo' on 'foo bar': match [0,3) 'foo'   bre '\bfoo' on 'bfoo': no match
bre 'o\B' on 'foo': match [1,2) 'o'
```

kriya's `grep -c` measurement is now an assertion, `tests/bre.tcyr` § `gnu-operators`. On aab / ab / "foo bar" /
x the counts are 2, 3, 4, 4 and 1, as with GNU grep 3.12. A differential against GNU sed 4.10 (glibc regex)
over 9,000 random GNU-operator patterns differs only where niyama refuses `\{` with nothing to repeat, plus
one glibc error (ADR 0013 § Verification). kriya's `_nl_rx_unsupported` refusal, and the shared check it
planned, can go once its cyrius carries 1.2.0.
