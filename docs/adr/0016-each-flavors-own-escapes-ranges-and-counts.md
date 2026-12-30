# 0016 — an engine refuses what its flavor does not have, and what the flavor has and niyama does not

**Status**: Accepted
**Date**: 2026-12-30 (niyama 1.3.0)

## Context

The 1.2.1 review ([audit](../audit/2026-12-05-audit.md) § Deferred to 1.3.0) found answers that are wrong without a word.
`^/admin\z` in re2 matched `/adminz`. `\x41` in pcre matched `x41`. `[z-a]` compiled and matched nothing. `a**` in vim looked
for a star. After a search that found nothing, `group_start` still answered the span of the match before. Each repair changes
the answer to a pattern that compiles, or refuses one, and [ADR 0010](0010-surface-freeze.md) keeps that out of a patch. On
2026-12-05 the user placed them in a minor, 1.3.0.

This ADR amends ADR 0010: the surface stays frozen, and the answers listed below change.

## Decision

### 1. A call that finds nothing leaves no groups

After a `_match` or a `_search` that finds nothing, `_group_start` and `_group_end` answer -1 for every group, in bre, re2,
pcre and vim. That holds for a call with a bad `from` or `len`, and for one that gives up. Until 1.2.6 they answered for the
last match on that handle.

### 2. An escape that an engine does not have is refused

Each engine has the escapes of its own flavor that are listed here. Any other does not compile, and has a code of its own, so
a caller can tell it from a syntax error: `BRE_E_BAD_ESCAPE = 7`, `RE2_E_BAD_ESCAPE = 10`, `PCRE_E_BAD_ESCAPE = 13`,
`VIM_E_BAD_ESCAPE = 6`. Until 1.2.6 it was the byte behind the backslash.

A backslash before an ASCII character that is neither a letter nor a digit is that character in all four, where the flavor
means nothing else by it: `\.`, `\/`, `\-`, `\"`, `\_`.

| | bre | re2 | pcre | vim |
|---|---|---|---|---|
| Characters | `\n` `\r` `\t` `\a` `\f` `\v` `\0` | `\n` `\r` `\t` `\a` `\f` `\v` `\0` | `\n` `\r` `\t` `\a` `\f` `\0` | `\n` `\r` `\t` |
| Classes | `\w` `\W` `\s` `\S` | `\w` `\W` `\s` `\S` `\d` `\D` `\p{..}` `\P{..}` | as re2 | as re2 |
| Places | `\b` `\B` `\<` `\>` `` \` `` `\'` | `\b` `\B`; with `RE2_FLAG_GNU_ANCHORS` `\<` `\>` `` \` `` `\'` | `\b` `\B` `\K` | `\<` `\>` `\zs` `\ze` |
| Operators | `\(` `\)` `\{` `\}` `\+` `\?` `\|` `\1`–`\9` | | `\1`–`\9` | by the mode: `\(` `\)` `\|` `\{` `\+` `\?` `\=` `\*` `\.` `\[` `\^` `\$` |
| The flavor has it, niyama does not: refused | GNU sed's `\cX` `\dNNN` `\oNNN` `\xHH` | `\A` `\z` `\C` `\Q..\E` `\xHH` `\x{..}` `\NNN` | `\A` `\Z` `\z` `\G` `\e` `\cX` `\h` `\H` `\v` `\V` `\R` `\N` `\X` `\C` `\Q..\E` `\g` `\k` `\o{..}` `\xHH` `\NNN` | `\a` `\A` `\b` `\c` `\C` `\e` `\f` `\F` `\h` `\H` `\i` `\I` `\k` `\K` `\l` `\L` `\m` `\M` `\o` `\O` `\u` `\U` `\v` `\V` `\x` `\X` `\Z` `\_x` `\%..` `\@..` `\&` `~` |
| The flavor keeps it open, or refuses it: refused | every other letter | every other letter; a character past ASCII | every other letter | `\0`, every other letter; a character past ASCII |

Sources: POSIX XBD 9.3, the manuals of GNU grep 3.12 (§ 3.3) and GNU sed 4.10 (§ 5.8), RE2's `syntax.txt`, `pcre2pattern` of
PCRE2 10.50 (§ Backslash), and `:help pattern-atoms` of vim 9.2. All 94 printable ASCII characters were put behind a backslash
and asked of GNU grep, GNU sed, RE2 (2026-12), PCRE2 10.50 and vim 9.2 in its four modes.

What needs a word:

- **bre.** POSIX says nothing about a backslash before a letter. GNU grep reads the letter and warns, *stray \ before d*, and
  its manual keeps the meaning open. A library has no place for a warning, so `\d` is refused. This ends the line of
  [ADR 0013](0013-bre-gnu-operators-backrefs-leftmost-longest.md) that kept `\d` as `d`. GNU grep warns of `\/` and `\-` too; they
  stay, for nobody means anything else by them. The six letters are GNU sed's; `\0` for NUL is niyama's own.
- **re2.** RE2 itself reads `\<`, `\>`, `` \` `` and `\'` as the characters, as it does any sign. They are refused without
  `RE2_FLAG_GNU_ANCHORS`, for who writes `\<foo\>` mostly means the word ([ADR 0015](0015-gnu-anchors-in-re2-and-lifted-bre-limits.md)).
  ⚠ The text that `RE2::QuoteMeta` makes has a backslash before every sign, so these four have to lose theirs. In a bracket
  they are the characters, as before. `\1`–`\9` keep `RE2_E_BACKREF_UNSUPPORTED`, and `\p` without a known name
  `RE2_E_BAD_PROPERTY`.
- **pcre.** `\1` with a digit behind it is refused: PCRE2 reads all the digits, so `(a)\10` is group 10 or the character with
  the octal number 10. It was group 1 and a `0`.
- **`\0` with an octal digit behind it** is refused in bre, re2 and pcre, for the same reason. `\08` is NUL and an 8.
- **vim.** In very magic `%`, `&`, `@` and `~` need no backslash to be special, so there they are refused bare, and are
  characters with one. `~` is the last substitute string in magic too. In nomagic and very nomagic it is `\~`. `\p{L}` is
  niyama's own; vim's `\p` is a printable character.

**In a bracket:**

- **bre: a backslash is a character**, as in POSIX and GNU grep. `[^\/]` leaves out a backslash and a slash, `[\n]` is a
  backslash or an `n`, and `[a\]` ends at its `]`. (GNU sed turns `[\n]` into a newline before its matcher sees it.)
- **vim: a backslash is a character too**, but before `\`, `]`, `^`, `-` and in `\n`, `\r`, `\t`. Before any other letter or
  digit it is refused. vim has `\b`, `\e`, `\d65`, `\o40`, `\x41`, `\u..` there, which niyama has not, and reads a backslash and
  the letter for the rest. So `[\w]` is a backslash or a w in vim; niyama read its word class. Who writes it means the class,
  and gets an error now.
- **re2 and pcre** have in a bracket what they have outside, less the places and the operators. `[\p{L}]` is refused as
  before in pcre (`PCRE_E_UNICODE_PROP_UNSUPPORTED`) and now in re2. PCRE2 reads `[\b]` as a backspace, and `[\8]`, `[\9]`,
  `[\g]` and `[\k]` as the characters; all are refused.

### 3. A range that is none is refused

- **`[z-a]`** is `*_E_SYNTAX` in all four. It was an empty range.
- **A class is no end of a range.** `[a-\d]` is `*_E_BAD_ESCAPE` in re2, pcre and vim; the end was the `d`. `[A-[:digit:]]` is
  `*_E_SYNTAX` in bre and pcre. In bre and pcre a class starts no range either: `[[:digit:]-z]`, and `[\d-z]` in pcre. RE2 and
  vim take that `-` as itself, and so do niyama's.
- **`[a-c-e]`** is `BRE_E_SYNTAX`: POSIX leaves it open, and GNU grep and sed refuse it. The other three take the second `-` as
  itself, as their tools do.

### 4. Counts and quantifiers

- **An open count has the ceiling of 1,000 too** in re2, pcre and vim: `a{1001,}` is `*_E_TOO_LARGE`, as `a{1001}` was. bre's
  ceiling is 32,767 and has held for both since 1.2.6.
- **vim's braces are vim's**: `\{2,3}` closes with a plain `}`, `\{}` and `\{,}` are `*`, `\{,3}` starts at 0, and `\{3,2}` is
  `\{2,3}`. All of them were `VIM_E_SYNTAX`. `\{-,3}` had lost its 3.
- **vim takes one quantifier behind an atom.** `a**`, `a\+*` and `a*\{2}` are `VIM_E_SYNTAX` (vim's E871), and so is one with
  nothing in front of it: `\+a`, `\(\{2}\)`, `=a` in very magic (E866). A bare `*` in front is a star in magic, as in vim.

## The answers that change

Refused now:

| Engine | Pattern | It was |
|---|---|---|
| bre | `\d` `\x41` | the characters `d`, `x41` |
| re2 | `^/admin\z` `\x41` `\Q.\E` `\A` | `^/adminz`, `x41`, `Q.E`, `A` |
| re2 without the flag | `\<foo\>` | `<foo>` |
| re2 | `[\p{L}]` | one of `p{L}` |
| pcre | `\Aabc\z` `\x41` `\R` `\h` `\e` `\k<n>` | the letters |
| pcre | `\v` | a vertical tab; PCRE2 means any vertical space |
| pcre | `(a)\10` | group 1 and a `0` |
| bre, re2, pcre | `\012` | NUL and `12` |
| vim | `\a` `\f` `\v` `\0` | BEL, form feed, vertical tab, NUL |
| vim | `a\@=b` `a\&b` `\_s` `\%[a]` `~` | the characters |
| vim | `[\w]` `[\d]` `[\s]` | the class |
| all | `[z-a]` | nothing, or in `[^z-a]` everything |
| re2, pcre, vim | `[a-\d]` | `[a-d]` |
| bre, pcre | `[[:digit:]-z]`; pcre `[\d-z]`; bre `[a-c-e]` | the `-` was itself |
| re2, pcre, vim | `a{1001,}` | it compiled |
| vim | `a**` `a*\{2}` `\+a` | the second, or the first, was a character |

Answers something else:

| Engine | Pattern | 1.2.6 | 1.3.0 |
|---|---|---|---|
| bre | `[^\/]*$` in `a\b/c\d` | (4,7) | (6,7), as sed |
| bre | `[\n]` | a newline | a backslash or an `n` |
| bre | `[a\]]` | an `a` or a `]` | an `a` or a backslash, then a `]` |
| vim | `[\.]` | a dot | a backslash or a dot |
| vim | `xa\{-,2}$` in `xaaaa` | (0,5) | no match |
| all | `group_start` after a search that finds nothing | the span of the match before | -1 |

Compiles now: vim's `a\{2,3}`, `a\{}`, `a\{,3}`, `a\{3,2}`.

A pattern that was refused before can have another code: what comes first in it decides, and `\x41[` stops at the `\x` now.

## Consequences

- **Positive**
  - A pattern that is written for another engine, or for more than niyama has, says so when it is compiled. An allow list or a
    deny list no longer fails open on `\z`.
  - An escape that compiles means what the flavor means by it. `tests/niyama.tcyr` holds the whole table, each printable
    character in each engine and mode.
- **Negative**
  - A `grep` on niyama's bre has to take the backslash out itself if it wants GNU's reading of `\d`. The error code tells it.
  - Text quoted by `RE2::QuoteMeta` does not compile in re2 when it holds `<`, `>`, `'` or a backquote.
  - `[\w]` in vim has to be written `\w`, or `[0-9A-Za-z_]`.
- **Neutral**
  - The escapes that are refused can be added later. Nothing that compiles will change its meaning by it.
  - A compile in vim takes 1.6 to 2.8 % more instructions. A call that finds nothing right behind one that did takes about
    320 more, to clear the groups. The rest is within 1 %.

## Alternatives considered

- **Refuse nothing, and add the escapes.** `\A`, `\z` and `\x41` would be small. No consumer asked, and the unknown letters
  would stay a silent answer. It is still open for each.
- **`*_E_SYNTAX` for a bad escape.** A caller that wants to drop the backslash, as GNU grep does, could not tell when.
- **Read `[\w]` in vim as vim does.** The class would have become two characters without a word.
- **Keep `[\d-z]` in pcre**, as Perl does with a warning. PCRE2 refuses it, and gives the same reason: it has no warning.
