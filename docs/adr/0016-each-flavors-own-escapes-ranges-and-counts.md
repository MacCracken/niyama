# 0016 — an engine refuses what its flavor does not have, and what it takes means what the flavor means by it

**Status**: Accepted
**Date**: 2026-12-30 (niyama 1.3.0)

## Context

The 1.2.1 review ([audit](../audit/2026-12-05-audit.md) § Deferred to 1.3.0) found answers that are wrong without a word.
`^/admin\z` in re2 matched `/adminz`. `\x41` in pcre matched `x41`. `[z-a]` compiled and matched nothing. `a**` in vim looked
for a star, and `x\|^b` for a `^`. `[é]` took `ã`. After a search that found nothing, `group_start` still answered the span
of the match before. Each repair changes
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
- **re2.** RE2 reads `\<`, `\>`, `` \` `` and `\'` as the characters, as it does any sign, and `RE2::QuoteMeta` writes them.
  So does niyama without `RE2_FLAG_GNU_ANCHORS` ([ADR 0015](0015-gnu-anchors-in-re2-and-lifted-bre-limits.md)), as before.
  The roadmap wanted them refused there; RE2 does not. `\1`–`\9` keep `RE2_E_BACKREF_UNSUPPORTED`, and `\p` without a known name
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

### 5. The rules of each flavor

Each of these is the flavor's own rule, and the flavor's tool was asked: RE2 2026-12, PCRE2 10.50, GNU grep 3.12 with GNU sed
4.10, and vim 9.2. `tests/flavor_rules.tcyr` holds the answers.

**vim**

- **What is special without a backslash in very magic is a character with one**: `\+` `\?` `\=` `\<` `\>`. A bare `<` and `>` are
  the ends of a word there, and a bare `}` that closes nothing is itself.
- **`^` and `$` are anchors at the ends of a branch**, not of the pattern alone: behind `\(` and `\|`, before `\)` and `\|`, and
  beside a `\n`. In very magic, and as `\^` and `\$` in very nomagic, they are it anywhere.
- **A `*` at the start of a branch is a star, and so is one behind an anchor `^`**, in magic and in very magic.
- **A `\ze` counts on the path that met it.** On another path the match ends where it ends. A `\ze` left of the `\zs` makes the
  match empty at the `\zs`.
- **`\<` and `\>` know words past ASCII.** Of Latin-1 a word character is what vim's default `iskeyword` has: `µ` and U+00C0 to
  U+00FF. Above, it is a letter, a mark or a number by its Unicode category, but none among the symbols from U+2000 on. Han,
  Hiragana, Katakana, Hangul, Braille, and raised and lowered signs are words of their own, as in vim. vim goes by a table of
  its own: it takes emoji too, and each sign that is not in the table, about 5,000. niyama does not.
- **A character past ASCII in a bracket is one character**, and a range goes by characters (also re2). See below.
- **A round of a loop that took nothing ends the loop**, as in vim's new engine, the one it uses by itself. Its old engine goes
  on. What a group holds after such a round is still niyama's: the last round that took something, where vim has nothing.

**re2**

- **A `*` on a body that can match nothing is `(x+)?`**, as RE2 compiles it. `x{n,}` is n copies with a `+` on the last.
- **A character past ASCII in a bracket is one character.** `(?i)` takes every form of a letter there, `ς` for `σ` and the Kelvin
  sign for `k`, as RE2 does. An ASCII letter in a bracket takes ASCII letters only, as a literal of it does.
- A pattern can have 4,096 such characters and ranges. More is `*_E_TOO_LARGE`, in vim too.

**pcre**

- **A group is set when it closes.** `\1` inside group 1 is the text of the round before, and `(?(1)…)` there asks for the round
  before. [Architecture 006](../architecture/006-a-pcre-group-is-set-when-it-closes.md) is the design note.
- **A condition on a group that the pattern does not have is `PCRE_E_BAD_CONDITION`.** The group may come later.
- **A backreference under `(?i)` finds its text in either case**, a character past ASCII by its small letter, as a literal does.
  For a backreference the `(?i)` ends with its group, as in PCRE2. For letters and brackets it holds to the end of the pattern
  ([ADR 0007](0007-v070-catchup-no-unicode-dep.md)). So `((?i)a)\1` over `aA` finds nothing, which was right in 1.2.6 too.

**bre**

- **`[.a.]` and `[=a=]` in a bracket are the character a.** A collating symbol can end a range, an equivalence class cannot. No
  symbol has a longer name in niyama's bytes, so `[[.ab.]]` and `[[.space.]]` are `BRE_E_SYNTAX`, as in GNU grep, and so is a
  `[.` or `[=` that does not close.

The roadmap did not name five of these. They are the same defect in the sibling engine or the same rule in another mode, and
were taken with it: re2's bracket and pcre's missing group (both from the [1.2.4 review](../audit/2026-12-22-audit.md)), vim's
loops, and in very magic the `*` in front and the bare `}`.

## The answers that change

Refused now:

| Engine | Pattern | It was |
|---|---|---|
| bre | `\d` `\x41` | the characters `d`, `x41` |
| re2 | `^/admin\z` `\x41` `\Q.\E` `\A` | `^/adminz`, `x41`, `Q.E`, `A` |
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
| re2, vim | `[ω-α]` `[é-e]` | their bytes |
| pcre | `(?(3)a\|b)` without a third group | `b` |
| bre | `[[.ab.]]` `[[.space.]]` `[[.a]` `[a[=]` | their characters |

Answers something else:

| Engine | Pattern | 1.2.6 | 1.3.0 |
|---|---|---|---|
| bre | `[^\/]*$` in `a\b/c\d` | (4,7) | (6,7), as sed |
| bre | `[\n]` | a newline | a backslash or an `n` |
| bre | `[a\]]` | an `a` or a `]` | an `a` or a backslash, then a `]` |
| vim | `[\.]` | a dot | a backslash or a dot |
| vim | `xa\{-,2\}$` in `xaaaa` | (0,5) | no match |
| all | `group_start` after a search that finds nothing | the span of the match before | -1 |
| bre | `[[.a.]]` in `x[.a]` | (3,5) | (3,4) |
| bre | `[[=a=]]` in `x=a` | no match | (2,3) |
| re2 | `(\|a)*` in `aa` | (0,2) | (0,0) |
| re2 | `(a*)*b` in `b`, group 1 | -1 | (0,0) |
| re2, vim | `^[é]$` in `ã` | (0,2) | no match |
| re2, vim | `^[^é]$` in `ã` | no match | (0,2) |
| pcre | `(a(?(1)b\|c))` in `ac`; in `ab` | no match; (0,2) | (0,2); no match |
| pcre | `(?i)(a)\1` in `aA` | no match | (0,2) |
| pcre | `(?:(a\|b\1)x)+` in `axbax` | (0,2) | (0,5) |
| vim, very magic | `a\+` in `aa+` | (0,2) | (1,3) |
| vim, very magic | `<foo>` in `a foo` | no match | (2,5) |
| vim, very magic | `\<foo\>` in `foo <foo>` | (0,3) | (4,9) |
| vim | `x\\|^b` in `ba` | no match | (0,1) |
| vim | `\(a$\)` in `ba` | no match | (1,2) |
| vim | `^*` in `*` | (0,0) | (0,1) |
| vim, very nomagic | `a\$b` in `a$b` | (0,3) | no match |
| vim | `a\\|b\zec` in `a` | (0,-1) | (0,1) |
| vim | `a\zeb\zsc` in `abc` | (2,1) | (2,2) |
| vim | `\<é` in `é` | no match | (0,2) |
| vim | `caf\>` in `café` | (0,3) | no match |
| vim | `\(\\|a\)*` in `aa` | (0,2) | (0,0) |
| vim | `\(a*\)*b` in `b`, group 1 | -1 | (0,0) |

Compiles now: bre's `[a\]`, vim's `a\{2,3}`, `a\{}`, `a\{,3}`, `a\{3,2}`, and in very magic `*a`, `a}` and `\{2}`.

A pattern that was refused before can have another code: what comes first in it decides, and `\x41[` stops at the `\x` now.

## Consequences

- **Positive**
  - A pattern that is written for another engine, or for more than niyama has, says so when it is compiled. An allow list or a
    deny list no longer fails open on `\z`.
  - An escape that compiles means what the flavor means by it. `tests/niyama.tcyr` holds the whole table, each printable
    character in each engine and mode.
  - A pattern that works in vim, RE2, PCRE2 or grep gives the same match here, but for what is documented to differ.
- **Negative**
  - A `grep` on niyama's bre has to take the backslash out itself if it wants GNU's reading of `\d`. The error code tells it.
  - `[\w]` in vim has to be written `\w`, or `[0-9A-Za-z_]`.
- **Neutral**
  - The escapes that are refused can be added later. Nothing that compiles will change its meaning by it.
  - A compile takes up to 8 % more instructions where it has a loop, and 25 % for a `(?i)` bracket with characters past ASCII
    ([benchmarks](../benchmarks.md) § v1.3.0). A search costs what it did, but for vim's `\<` and `\>` in text past ASCII. A call
    that finds nothing right behind one that did takes about 320 more, to clear the groups.
  - Five opcodes are new, at the next free numbers and private: re2 20 and 21, vim 17 and 18 (a bracket with characters past
    ASCII), pcre 31 (the end of a group that can be asked for while it is open).

## Alternatives considered

- **Refuse nothing, and add the escapes.** `\A`, `\z` and `\x41` would be small. No consumer asked, and the unknown letters
  would stay a silent answer. It is still open for each.
- **`*_E_SYNTAX` for a bad escape.** A caller that wants to drop the backslash, as GNU grep does, could not tell when.
- **Read `[\w]` in vim as vim does.** The class would have become two characters without a word.
- **Keep `[\d-z]` in pcre**, as Perl does with a warning. PCRE2 refuses it, and gives the same reason: it has no warning.
- **Refuse `\<` in re2 without `RE2_FLAG_GNU_ANCHORS`**, as the roadmap had it. RE2 takes it.
- **vim's own table of signs for `\<`.** Exact, and some 400 ranges of a table that vim itself has not kept up to date.
- **A bitmap of characters for a bracket.** 140 KB each ([architecture 003](../architecture/003-class-bitmap-is-byte-only.md)). The
  ranges take 8 bytes each and are looked for by halving.
- **vim's loops exactly, groups too.** It takes a second mark for each place in a program. What is left without it is rare: 80 of
  40,000 patterns full of such loops have another extent than in vim, 823 had.
