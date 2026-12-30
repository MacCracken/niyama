# 0015 — re2 takes GNU's four anchors behind a flag, and bre gives up three limits POSIX does not have

**Status**: Accepted
**Date**: 2026-12-29 (niyama 1.2.6)

## Context

kriya (a coreutils-equivalent, `grep` and `find -regex` on niyama) filed three issues on 2026-12-24
(`docs/development/issues/archive/2026-12-24-niyama-*.md`):

1. **re2 reads `\<` and `\>` as the characters `<` and `>`** (High: a silent wrong answer). GNU's ERE has them as
   anchors, so `grep -E '\<foo\>'`, an everyday pattern, selected the wrong lines. RE2's own syntax has neither.
2. **bre refuses a tenth group, a count above 1,000 and `x\{0\}*`.** POSIX numbers nine groups for `\1`–`\9` and says
   nothing about how many a pattern may have; glibc counts to 32,767; the third is defined and matches the empty string.
3. **bre's step budget is charged for compares that are not made.** `\(.\{20,\}\)\1` gave up on a line of 500 bytes.

The third is a plain repair. The first two add a flag bit and accept patterns that were refused, and ADR 0010 sends new
surface to a v1.x minor.

## Decision

### 1. `RE2_FLAG_GNU_ANCHORS = 2`, an option of `niyama_re2_compile_opts`

Under it `\<` is the start of a word, `\>` its end, `` \` `` the start of the subject and `\'` its end. Without it every
pattern means what it meant: the byte behind the `\`. (Since 1.3.0 they are refused without it:
[ADR 0016](0016-each-flavors-own-escapes-ranges-and-counts.md).) It can be combined with `RE2_FLAG_LONGEST`, and `grep -E` wants both.

- No new opcode. `\<` and `\>` are `RE2_OP_BOUNDARY` with an operand (0 `\b`, 1 the word starts here, 2 it ended here);
  `` \` `` and `\'` are `RE2_OP_BOS` and `RE2_OP_EOS`, so `(?m)` does not change them.
- A word is what `\b` takes for one: ASCII letters, digits and `_`.
- In a bracket they stay the character, and `\<*` is an optional anchor, as in GNU grep.
- The compile learns the flags before it parses. Both entry points go through one private function.

### 2. bre: groups past the ninth, counts to `RE_DUP_MAX`, and a repetition of nothing

- **From the tenth `\(` on a group only groups.** No `\N` can name it, it has no save slots, and
  `niyama_bre_group_start` answers -1 for it. The layout of the save table (architecture note 002) stays.
- Such a group emits no instruction, so the 4,096 instructions of a program do not bound how deep the parser goes. Groups
  nest at most 1,000 deep, re2's ceiling (ADR 0014); deeper is `BRE_E_TOO_LARGE`.
- **The ceiling of a `\{n,m\}` count is 32,767**, glibc's. What binds first is the program: `a\{4000\}` compiles and
  `a\{5000\}` is `BRE_E_TOO_LARGE`, where GNU grep takes it. `BRE_MAX_QSPLITS` goes from 1,000 to 4,096.
- **An atom repeated zero times can be repeated again** and is empty: `x\{0\}*`, `x\{0\}\{3\}`. A bad count behind it is
  still `BRE_E_SYNTAX`.

### 3. A backreference compare is charged for the bytes it read

One step for each 32 bytes that were equal, in bre and in pcre. Until 1.2.5 it was charged for the whole group before the
compare, in bre even when the rest of the subject was too short to hold it. The bound of ADR 0014 stands: the work that is
done is the work that is counted.

### 4. It ships in a patch

A release of a folded library is a patch unless the user asks for a minor, and nobody who does not pass the new flag gets
another answer to a pattern that compiled. This ADR is the record ADR 0010 asks for. The next minor stays what the
roadmap says: the changes that do alter answers (§ 1.3.0), among them refusing the escapes an engine does not know.

## Consequences

- **Positive**
  - `grep -E '\<foo\>'` can be right on niyama, in linear time, with no rewriting of the pattern.
  - No BRE has to be renumbered or sent to another engine because it has ten groups.
  - `\(.\{20,\}\)\1` over 500, 1,000 and 2,000 bytes takes 0.59, 2.4 and 9.9 million steps; it took 1.2, 7.4 and 50.6.
- **Negative**
  - A caller that does not pass the flag still gets the silent answer of issue 1. That ends with § 1.3.0 item 2.
  - `RE2_E_INVALID_FLAGS` no longer comes for the flags value 2 or 3. A program that probed for it sees the flag.
  - A group past the ninth looks like one that did not take part. `group_start` cannot tell the two apart.
  - Step counts after a search with a backreference are lower than 1.2.5's.
- **Neutral**
  - The budget still ends a long line: the walk itself is quadratic, so at 100 million steps `\(.\{20,\}\)\1` gives up
    past about 6,300 bytes.

## Alternatives considered

- **The four anchors always on in re2.** It would change the meaning of patterns that compile today, in an engine whose
  contract is RE2's syntax.
- **Refusing them without the flag, now.** That is § 1.3.0 item 2, for all engines at once and with its own notice.
- **A non-capturing spelling in bre** (`\(?:`). It is no BRE, and it would leave the ten-group pattern of the issue refused.
- **More save slots in bre.** `MAX_SAVES = 20` is frozen (ADR 0010), and every Pike thread would carry the new ones.
