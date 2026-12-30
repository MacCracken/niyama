# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [1.3.0] — 2026-12-30

A pattern means in each engine what its flavor means by it, or it is refused. This minor takes the findings of the 1.2.1
review that change answers. The user placed them here on 2026-12-05.
[ADR 0016](docs/adr/0016-each-flavors-own-escapes-ranges-and-counts.md) has the rules and the reasons. **Pin: cyrius 6.8.7**
(was 6.8.6), a released cyrius.

⚠ **Read the two lists below before you take this release.** A pattern in the first list no longer compiles, and one in the
second finds something else. Where a flavor has a tool, the new answer is the tool's: RE2, PCRE2 10.50, GNU grep 3.12 and sed
4.10, and vim 9.2 were asked.

### Breaking: refused now

Each of these compiled in 1.2.6. The four `*_E_BAD_ESCAPE` codes are new.

- **An escape that the engine does not have** is `BRE_E_BAD_ESCAPE` (7), `RE2_E_BAD_ESCAPE` (10), `PCRE_E_BAD_ESCAPE` (13) or
  `VIM_E_BAD_ESCAPE` (6). It was the character behind the backslash. ADR 0016 has the table of all escapes.
  - bre: a backslash before a letter that is none of `n r t a f v w W s S b B`. `\d` was a d, `\x41` was `x41`.
  - re2: `^/admin\z` found `/adminz`. `\A`, `\x41`, `\Q.\E`, `\C`, and `[\p{L}]`.
  - pcre: `\A`, `\z`, `\Z`, `\x41`, `\R`, `\h`, `\e`, `\Q..\E`, `\k<n>` and `\g1` were letters, and `\v` a vertical tab. `(a)\10` was
    group 1 and a 0.
  - bre, re2, pcre: `\012` was NUL and 12.
  - vim: `\a`, `\f`, `\v` and `\0` were BEL, form feed, vertical tab and NUL. `\@=`, `\&`, `\%[]`, `\_s`, `\e`, `\c`, `~` and
    every other letter were the characters; in very magic a bare `@`, `&`, `%` and `~`.
  - re2 and vim: a backslash before a character past ASCII, `\é`. It compiled and matched nothing.
  - vim, in a bracket: a letter or a digit, but for `\n`, `\r` and `\t`. `[\w]`, `[\d]` and `[\s]` were the classes; vim has none
    there.
- **A range that is none** is `*_E_SYNTAX`. `[z-a]` was empty, in all four engines. In re2 and vim a range goes by characters
  now, so `[ω-α]` is refused too; it was a set of bytes. In bre and pcre `[[:digit:]-z]`, in bre `[A-[:digit:]]` and
  `[a-c-e]`, in pcre `[\d-z]`. `[a-\d]` was `[a-d]` in re2, pcre and vim, and is a bad escape.
- **An open count past 1,000**, `a{1001,}`, in re2, pcre and vim (`*_E_TOO_LARGE`).
- **More than 4,096 characters and ranges past ASCII** in the brackets of one pattern, in re2 and vim (`*_E_TOO_LARGE`).
- **vim: a second quantifier behind the first** (`a**`, `a*\{2}`), and one with nothing in front of it (`\+a`; `=a` in very magic),
  are `VIM_E_SYNTAX`. Each was a character.
- **pcre: a condition on a group that the pattern does not have**, `(?(3)a|b)`, is `PCRE_E_BAD_CONDITION`. It took `b`.
- **bre: `[.` or `[=` in a bracket with anything but one byte between it and its end**: `[[.ab.]]`, `[[.space.]]`, `[[.a]`, `[a[=]`
  are `BRE_E_SYNTAX`. They were characters.
- A pattern that was refused can have another code: the first thing that is wrong in it gives it.

### Breaking: answers something else

| Engine | Pattern | Subject | 1.2.6 | 1.3.0 |
|---|---|---|---|---|
| all four | groups after a search that finds nothing | | the match before | -1 |
| bre | `[^\/]*$` | `a\b/c\d` | (4,7) | (6,7) |
| bre | `[\n]` | | a newline | a backslash or an n |
| bre | `[a\]]` | | an a or a ] | an a or a backslash, then a ] |
| bre | `[[.a.]]` | `x[.a]` | (3,5) | (3,4) |
| bre | `[[=a=]]` | `x=a` | none | (2,3) |
| re2 | `(\|a)*` | `aa` | (0,2) | (0,0) |
| re2 | `(a*)*b`, group 1 | `b` | -1 | (0,0) |
| re2, vim | `^[é]$` | `ã` | (0,2) | none |
| re2, vim | `^[^é]$` | `ã` | none | (0,2) |
| re2, vim | `[α-ω]` | `Ω` | (0,2) | none |
| pcre | `(?i)(a)\1` | `aA` | none | (0,2) |
| pcre | `(a(?(1)b\|c))` | `ac` | none | (0,2) |
| pcre | `(a(?(1)b\|c))` | `ab` | (0,2) | none |
| pcre | `(?:(a\|b\1)x)+` | `axbax` | (0,2) | (0,5) |
| vim | `[\.]` | | a dot | a backslash or a dot |
| vim | `xa\{-,2\}$` | `xaaaa` | (0,5) | none |
| vim | `x\\|^b` | `ba` | none | (0,1) |
| vim | `\(a$\)` | `ba` | none | (1,2) |
| vim | `a\n^b` | `a`, newline, `b` | none | (0,3) |
| vim | `^*` | `*` | (0,0) | (0,1) |
| vim | `a\\|b\zec` | `a` | (0,-1) | (0,1) |
| vim | `a\zeb\zsc` | `abc` | (2,1) | (2,2) |
| vim | `\<é` | `é` | none | (0,2) |
| vim | `caf\>` | `café` | (0,3) | none |
| vim | `\(\\|a\)*` | `aa` | (0,2) | (0,0) |
| vim | `\(a*\)*b`, group 1 | `b` | -1 | (0,0) |
| vim, very magic | `a\+` | `aa+` | (0,2) | (1,3) |
| vim, very magic | `<foo>` | `a foo` | none | (2,5) |
| vim, very magic | `\<foo\>` | `foo <foo>` | (0,3) | (4,9) |
| vim, very magic | `a^*` | `a*` | (0,1) | none |
| vim, very nomagic | `a\$b` | `a$b` | (0,3) | none |

The rules behind the rows:

- **A call that finds nothing leaves no groups.** `_group_start` and `_group_end` answer -1 in bre, re2, pcre and vim, also after
  a bad `from` or `len` and when the budget runs out.
- **A backslash in a bracket is a character**, in bre always, in vim before a sign other than `\ ] ^ -`.
- **A character past ASCII in a bracket is one character** in re2 and vim, and a range goes by characters. They were bytes.
  Under `(?i)` every form of the letter is one in re2: `[σ]` takes `ς` and `Σ`. In bre and pcre they are bytes still, as in
  PCRE2 without its UTF option.
- **re2: a star on a body that can match nothing** is `(x+)?`, as RE2 compiles it. **vim: a round that took nothing ends its loop**, as
  in vim's new engine. In both a group that such a round went through has the empty text, where it had none.
- **pcre: a group is set when it closes.** `\1` inside group 1 is the text of the round before, and a condition inside it asks for
  that round. **A backreference under `(?i)`** finds its text in either case. For a backreference a `(?i)` ends with
  its group, as in PCRE2: `((?i)a)\1` over `aA` finds nothing, as before.
- **bre: `[.a.]` and `[=a=]`** in a bracket are the character a.
- **vim: `^` and `$` are anchors at the ends of a branch** and beside a `\n`, not at the ends of the pattern alone; as `\^` and `\$` in
  very nomagic anywhere. **A `*` in front, or behind an anchor `^`, is a star.**
- **vim, very magic: a bare `<` and `>` are the ends of a word**, and `\<`, `\>`, `\+`, `\?` and `\=` the characters.
- **vim: `\<` and `\>` know words past ASCII**: letters, marks and numbers, and Han, Hiragana, Katakana and Hangul each a word of its
  own. vim also takes emoji and some 5,000 signs for word characters; niyama does not.
- **vim: a match has an end on a path that met no `\ze`**, and none ends before it starts.

### What to do when you take it

- **Your own patterns:** compile each once and look for a 0. `*_last_error()` says why. In place of `\A` and `\z` in re2 and pcre
  write `^` and `$` (without `(?m)` they are the same); for `\d` in bre `[0-9]`; for `[\w]` in vim `\w`, or `[0-9A-Za-z_]`; for `\x41` the character.
- **Patterns that a user types:** report `*_E_BAD_ESCAPE` as what it is, an escape that this engine does not have.
- **A `grep -G` on bre** that wants GNU's reading of `\d`, a d with a warning, takes the backslash away when it gets
  `BRE_E_BAD_ESCAPE`.
- **Text that is quoted for a pattern:** a quoter that puts a backslash before letters and digits too does not work any more.
  In a bre bracket a backslash is a character, so quote nothing there.
- **Code that reads groups after a search that answered -1** gets -1.

### Compiles now

- vim: `a\{2,3}` with a plain `}`, `a\{}`, `a\{,}`, `a\{,3}`, and `a\{3,2}`, which is `a\{2,3}`. In very magic `*a`, `(*a)`, `a}` and
  `\{2}`, each sign a character.
- bre: a bracket that ends in a backslash: `[a\]` is an a or a backslash. The backslash took the `]`, so it did not close.
- bre and re2: a few brackets that were cut at the wrong place, as `[è-ñ-[:alpha:]]` in re2 and `[a[...]\20]` in bre.

### Added

- `BRE_E_BAD_ESCAPE = 7`, `RE2_E_BAD_ESCAPE = 10`, `PCRE_E_BAD_ESCAPE = 13`, `VIM_E_BAD_ESCAPE = 6`. No other public name is new.

### Unchanged

- re2 without `RE2_FLAG_GNU_ANCHORS` reads `\<`, `\>`, `` \` `` and `\'` as the characters, as RE2 does. The roadmap had them among the
  refused.
- No public name is gone. Budgets, limits and the header layouts are 1.2.6's.

### Changed

- Pin cyrius 6.8.6 → 6.8.7; `lib/` re-vendored, `cyrius deps --verify` clean (39 files). Before any source change the suite and
  the fuzz harnesses passed on it with no warning, and the bundle regenerated byte for byte.
- `x{n,}` is n copies with a `+` on the last in re2 and vim. It was a copy more with a `*` on it.
- [Architecture 006](docs/architecture/006-a-pcre-group-is-set-when-it-closes.md) is new: the design note for pcre's open groups.

### Tests / fuzz

- `cyrius test`: **1,398 → 2,131** assertions. `tests/flavor_rules.tcyr` is new (406): a row is a pattern, a subject and the
  whole answer, the match and every group, as the flavor's own tool gives it. `tests/niyama.tcyr` 40 → 365: every printable
  character behind a backslash, outside and inside a bracket, in each engine and mode.
- **Against 1.2.6**: 801,000 random patterns on 12 subjects each, every group and error code: bre 48,000, re2 285,000, pcre
  180,000, vim 288,000. 590,878 are the same. Every other one is in a class of the lists above, none is unexplained.

  | | bre | re2 | pcre | vim |
  |---|--:|--:|--:|--:|
  | the same | 36,805 | 240,293 | 146,708 | 167,072 |
  | refused now | 9,285 | 33,264 | 28,669 | 49,887 |
  | answers something else | 1,328 | 3,850 | 308 | 9,834 |
  | compiles now | 7 | 41 | 0 | 42,050 |
  | refused, with another code | 575 | 7,552 | 4,315 | 19,157 |

- **Against the tools**, the same patterns: of the 15,129 that answer something else and could be asked, 14,224 are now the
  tool's to the last group. The other 905 are mostly three things, none of them new: a quantifier that vim or PCRE2 refuses,
  what a group holds after an empty round in vim, and a `(?i)` that ends with its group in PCRE2 and with the pattern here
  (ADR 0007). RE2 was asked as release 2026-12, vim's answer is its new engine's. RE2 does not agree with itself on `a(?:|b+)*`: it finds (0,3) in `abb`, and (0,1) with a `^` in
  front; niyama says (0,1), as Perl does.
- Beside those: 5,858 letters under `(?i)` alone in a bracket and 40,000 brackets of ranges in re2, `\<` and `\>` beside 43,292
  characters in vim, and 60,000 patterns full of groups that name themselves in pcre. 5,843 of the last had another answer than
  PCRE2's in 1.2.6, and 100 have now.
- 122 faults were planted in the new code. 117 turn the suite red, and 5 change no answer.
- `cyrius fuzz`: 1,729, unchanged; the harnesses make the new shapes too.
- The suite passes on x86_64, on aarch64 and riscv64 under qemu, and on cx (cxvm); it builds for Windows and agnos with no
  warning.

### Bench

Counted in instructions: [docs/benchmarks.md](docs/benchmarks.md) § v1.3.0 has the tables. niyama's own bench: bre +0.04 %, re2
+0.14 %, pcre −0.32 %, fuzzy 0.00 %, vim +1.57 %. A compile takes up to 8 % more where the pattern has a loop. A search costs
what it did, but for vim's `\<` and `\>` (+1.5 % in English text, 2.5 times as much in Russian, where no word began before) and
a bracket with characters past ASCII (+10 % in re2).

### ABI summary

- Error codes: bre 0–7, re2 0–10, pcre 0–13, vim 0–6; each new one is the next free number.
- Opcodes: the frozen ones are 1.2.6's. Five are new and private: re2 20 and 21, vim 17 and 18 (a bracket with characters past
  ASCII), pcre 31 (the end of a group that can be asked for while it is open). `PCRE_OP_BACKREF` has bit 16 for `(?i)`, and
  vim's SPLIT bit 8 for a loop that can match nothing.
- A compiled pattern has a list of ranges behind its literal block when a bracket needs one, 8 bytes each. Reserved codes and
  slots are what they were.

## [1.2.6] — 2026-12-29

The three issues kriya filed on 2026-12-24. re2 can read GNU's `\<` and `\>`, bre takes patterns it refused, and the step
budget for backreferences counts the work that is done. **Pin: cyrius 6.8.6** (was 6.8.4), a released cyrius. **No pattern
that compiled answers anything else**, but for a search with a backreference that gave up and now has the steps to finish.

A patch with one new public name and three lifted refusals, which ADR 0010 sends to a minor:
[ADR 0015](docs/adr/0015-gnu-anchors-in-re2-and-lifted-bre-limits.md) says why.

### Added

- **`RE2_FLAG_GNU_ANCHORS = 2` for `niyama_re2_compile_opts`** (issue `re2-word-anchors-read-as-literals`). With it `\<` is
  the start of a word, `\>` its end, `` \` `` the start of the subject and `\'` its end, as in GNU's ERE. Without it each is
  still the character behind the `\`: `\<foo` looks for `<foo`, with no error. ⚠ **A `grep -E` has to pass the flag**:
  `RE2_FLAG_LONGEST + RE2_FLAG_GNU_ANCHORS`. The flags values 2 and 3 were `RE2_E_INVALID_FLAGS` through 1.2.5.

### Fixed

- **bre refused a tenth group** (issue `bre-group-and-repeat-limits`; it was `BRE_E_SYNTAX`). A pattern may have any
  number. The first nine are captured; from the tenth on a group only groups, `niyama_bre_group_start` answers -1 for it.
  Groups nest at most 1,000 deep; deeper is `BRE_E_TOO_LARGE`.
- **bre refused a count above 1,000.** The ceiling is glibc's, 32,767. A compiled pattern has 4,096 instructions, so
  `a\{4000\}` compiles and `a\{5000\}`, which GNU grep takes, is still `BRE_E_TOO_LARGE`.
- **bre refused `x\{0\}*`** and every other repetition of something repeated zero times. It is empty.
- **A backreference was charged for bytes it did not compare** (issue `bre-budget-charges-compares-not-made`), in bre and
  in pcre. `\(.\{20,\}\)\1` gave up on a line of 500 bytes under the default budget and now takes 0.59 million steps there
  (1.19 before); over 2,000 bytes 9.9 million (50.6). It is quadratic, so a long line still gives up: past about 6,300 bytes
  at a budget of 100 million. `niyama_bre_last_step_count` and `niyama_pcre_last_step_count` are lower than in 1.2.5
  where a compare stopped early.

### Changed

- **A search for a pattern that begins with an anchor skips to its first byte** (bre, re2): `\<foo\>`, `^foo`, re2's
  `\bfoo`. It tried every place.
- `BRE_MAX_QSPLITS`, a public name, goes from 1,000 to 4,096.
- Pin cyrius 6.8.4 → 6.8.6; `lib/` re-vendored (39 files, none new), `cyrius deps --verify` clean. Before any source change
  the suite and the fuzz harnesses passed on it with no warning, and the bundle regenerated byte for byte.
- The bundle has seven new names: the flag, and the internal `_re2_compile`, `_re2_gnu`, `_bre_same_len`, `_bre_nest`,
  `_BRE_MAX_NEST` and `_BRE_DUP_MAX`. `_bre_bytes_eq`, internal too, is gone.

### Tests / fuzz

- `cyrius test`: **1,340 → 1,398** assertions: re2 265 → 290, bre 299 → 327, pcre 367 → 372. 19 faults were planted in the
  new code: 18 are red, and the last changes no answer.
- `cyrius fuzz`: 1,729, unchanged.
- **Against 1.2.5**, random patterns on 40 subjects each, every match, group and error code: 17,242 patterns in re2
  (`compile`, and `compile_opts` with 0 and with `RE2_FLAG_LONGEST`), in pcre and in vim, 8,619 in pcre with a
  backreference, and 22,605 in bre. No difference, but for 5,094 in bre that 1.2.5 refused.
- **Against GNU grep 3.12**, every match over 60 lines: 16,904 ERE patterns with both flags, 16,278 BRE patterns of up to
  nine groups and 4,465 of ten or more. 78 differ. For 77 niyama agrees with a third engine that was asked for every
  start and end, so GNU grep is wrong there; the last one ran out of its budget.
- The suite passes on x86_64, on aarch64 and riscv64 under qemu, and on cx (cxvm); it builds for Windows and agnos with no
  warning.

### Bench

Counted in instructions: [docs/benchmarks.md](docs/benchmarks.md) § v1.2.6 has the table. Over the 300,000-line fixture bre's
`\<foo\>` −85 %, `^fix` −83 %, `\<fixture\>` −61 %; patterns with no anchor in front are unchanged. niyama's own bench: bre
−10.5 %, re2 +0.02 %, pcre, fuzzy and vim unchanged.

### ABI summary

- New: `RE2_FLAG_GNU_ANCHORS = 2`. `RE2_OP_BOUNDARY` has an operand in bits 8..15 (0 `\b`, 1 `\<`, 2 `\>`).
- Opcodes, error codes, entry points and header layouts are 1.2.5's.

## [1.2.5] — 2026-12-26

bre, re2 and vim look for a pattern's literals a word at a time (cyrius issue
`2026-12-25-niyama-looks-for-its-literals-a-byte-at-a-time`). **Pin: cyrius 6.8.4** (was 6.8.0), a released cyrius; the
bundle on its own still compiles on 6.7.24. Every answer is 1.2.4's; the public API, the error codes, the opcodes, the
limits and the bundle's requires block are unchanged.

### Changed

- **The test for a pattern's required literals** (1.2.1, ADR 0014) looks for each literal's rarest byte with `memchr`, and
  no longer for its first one a byte at a time. Which byte is rare is a fixed guess made when the pattern is compiled: a
  wrong one costs time, never an answer. A call of `memchr` costs what seven to ten steps of a byte loop do, so after a
  hop of under 16 bytes the search walks a stretch of 24 bytes (up to 192 when the byte stays frequent), and it walks the
  last 8 places.
- **The skip to the next byte a match can start with** walks 16 bytes, then calls `memchr`. Four places: the three Pike
  matchers and bre's backreference matcher.
- pcre and fuzzy have neither loop and are unchanged.
- The bundle has one new name, `_nfa_next`, which is internal, and none is gone. The literal block in a compiled pattern
  keeps its size; the word that held a literal's length now holds five values of a byte each.
- Pin cyrius 6.8.0 → 6.8.4; `lib/` re-vendored (39 files, `lib/syscalls_riscv64_linux.cyr` new), `cyrius deps --verify`
  clean. Before any source change the suite and the fuzz harnesses passed on it with no warning, and the bundle
  regenerated byte for byte.

### Tests / fuzz

- `cyrius test`: **1,297 → 1,340** assertions. `tests/literal_search.tcyr` is new: subjects of 0 to 90 bytes that end where
  their page does with the next page not readable, a hit at each place and nowhere, in each engine; random literals
  against a plain loop; which byte of a literal is picked, and which four literals are kept; a pattern compiled before the
  engines' globals are set. The suite, the fuzz harnesses and a differential all stay green with a bound of the search
  gone, so the unreadable page is needed. 33 faults were planted: 32 are red, and the last (no early answer for a subject
  shorter than a literal) changes no answer.
- `cyrius fuzz`: 1,729, unchanged.
- Against 1.2.4: 6,630,450 searches of 221,015 random patterns gave the same starts, groups, errors and step counts on
  x86_64, and 46,440 the same as x86_64's on aarch64 and riscv64 (qemu).
- The suite passes on x86_64, on aarch64 and riscv64 hardware, on macOS (arm64 and x86_64 hardware) and on Windows
  hardware, where the row for the unreadable page is skipped by name. The new file passes on cx (cxvm) and under wine; the
  bundle compiles for agnos.

### Bench

Counted in instructions, not timed: the box was shared. [docs/benchmarks.md](docs/benchmarks.md) § v1.2.5 has the tables.
On x86_64, 1.2.4 → 1.2.5:
- The 300,000-line fixture, one search a line: `line.*005` −24 %, `[0-9][0-9]5 of` −14 %, `fixture` −1.1 % (every line holds
  it). A search of the whole of it for `Zebra`, which is not there: −81 %.
- 256 bytes: `[0-9].*zq` −72 %, `[a-z]* the end` −74 %, `xyz` −65 %.
- What costs more, of the rows counted: at 16 bytes and up, 2 % at most where the guess of the rare byte is right (`ax`
  over `acac…`), and 5 % for the skip where the first byte comes back every 18 bytes; below 16, about 60 instructions a
  search, 17 % of the shortest.
- ⚠ Where the guess is wrong, a search for a literal can take more than twice the instructions: `[a-z]e5` over a run of
  `5` +49 % at 64 bytes, `[a-z]et5` over `t5t5…` +112 % at 64 and +121 % at 256.
- A compile costs up to 4 % more in niyama's own bench patterns, and up to 7 % with four literals or more.
- On aarch64 and riscv64 (qemu) the same, but for `[a-z]57` over `5888…` at 16 bytes, 3 and 4 % more, and the last wrong
  guess above, +135 and +113 %.

### ABI summary

- No change: opcodes, error codes, entry points, limits and header layouts are 1.2.1's.

## [1.2.4] — 2026-12-22

Ten repairs, eight of them in pcre, two of which a pattern alone could use to corrupt memory or crash the process.
**Upgrade if any pcre pattern can come from outside the program.** **Pin: cyrius 6.8.0** (was 6.7.23), a released
cyrius; the bundle on its own still compiles on 6.7.24. The public API, the error codes, the opcodes and the bundle's
requires block are unchanged. The review is in [docs/audit/2026-12-22-audit.md](docs/audit/2026-12-22-audit.md).

### Security

- **pcre: a crafted pattern wrote past the matcher's slots** (CRITICAL, since 1.1.0). `X{0}` dropped X but kept its loop
  ids counted, so `(?:\b+){0}` repeated made every search clear, and store subject positions in, more slots than the
  4,116 there are: 5,000 units wrote 904 words past the block, 15,800 changed 461 words of a mapping the program owned,
  20,000 was SIGSEGV. A dropped atom now gives its ids back.
- **pcre: nested conditionals overflowed the native stack at compile time** (HIGH). `(?(1)` did not count toward
  1.2.1's cap of 250 nested groups: 15,000 of them (a 90 KB pattern) were SIGSEGV, 3,000 on a thread's 2 MiB stack.
  ⚠ They count now, so a pattern nested deeper than 250 through conditionals is refused as `PCRE_E_TOO_LARGE`.
- **pcre: a search did work its step limit does not see** (MEDIUM). The program's loop slots were cleared at every start
  offset, and a search that had spent its budget still visited every later start. A pattern of 4,000 loops over 10 MB
  took 22 to 33 s inside the default limit and now takes about 50 ms. The answer is the same -1; ⚠
  `niyama_pcre_last_step_count()` after it no longer grows with the starts that were left. Each `(?P>NAME)` and `(?R)`
  also scanned the whole program for its group: `(?<x>)` and 4,000 `(?P>x)` over 1,000 bytes took 3 to 4 s and now takes
  0.04 s, with the same step count. The compile finds the bounds.

### Fixed

⚠ The first four change what pcre answers; each new answer is PCRE2 10.50's unless noted.

- **`(?P>NAME)` into a counted group ran every copy of it.** `^(?<x>a){2}(?P>x)$` missed `aaa` and matched `aaaa`;
  `^(?<x>a){1,3}b(?P>x)$` matched `abaa`. The call runs the group's body once. The same held for a group number the
  branches of a `(?|...)` share.
- **A named group defined with `{0}` could not be called.** `(?<x>ab){0}^(?P>x)$` compiled, and each call failed at match
  time with no error. A `{0}` atom that holds a capturing group keeps its body behind a jump, and the body counts toward
  `PCRE_MAX_INSTRS`. That group may have no name itself: `^(?|(a){0}|(?<x>b))(?P>x)$` ran `b`. Such an atom can be
  quantified again too: `(?:(a){0})*` was `PCRE_E_SYNTAX`.
- **A backreference inside its own group could abandon the whole search** (since 1.2.1). `(?:(a|b\1)x)+` over `axbax`
  answered -1; it answers (0,2) again, as 1.2.0 did. PCRE2 has (0,5): keeping the previous iteration's capture until the
  group closes is still 1.3.0's (roadmap). So a miss that 1.2.1 got right only by giving up can match again, as in 1.2.0:
  `(?<x>\1|a)b?(?P>x)` over `ab`. Such a path can no longer move the position backwards or publish a start past the end,
  which 1.2.0 did.
- **A loop inside a repeated lookahead could stop one iteration early.** `^(?:(?<c>.)(?=(?P>c)+?\1))+` over `xyzxy`
  matched (0,1); it matches (0,2).
- **On cx and agnos a pcre recursion failed after `alloc_reset()`**: the recursion registers came back zeroed, which
  reads as a recursion already open. Native targets were unaffected.
- **Every engine: a refused lazy init lost the blocks it had been given.** With the allocator capped, each refused
  compile leaked up to 120 KB of mappings (bre). The next init uses them.
- **bre: `niyama_bre_search` on a 0 handle** left the previous call's `last_error` and step count in place. `match` and
  `search_at` have reset them since 1.2.1.

### Changed

- Pin cyrius 6.7.23 → 6.8.0; `lib/` re-vendored (38 files, `lib/fatal.cyr` new), `cyrius deps --verify` clean. Before
  any source change the suite and the fuzz harnesses passed on it with no warning, and the bundle regenerated byte for
  byte.
- The bundle has two new names, both internal, and none is gone: `_ny_hold` (`src/keep.cyr`) and `_pcre_link_calls`.
- The README's example `[deps]` lists `mmap`, which `dist/niyama.deps` has required since 1.2.2.

### Tests / fuzz

- `cyrius test`: **1,214 → 1,297** assertions: pcre 309 → 367, bre 292 → 299, re2 263 → 265, vim 169 → 171, fuzzy
  81 → 83, the reset test 14 → 26. Every repair has a row that is red on 1.2.3.
- `cyrius fuzz`: **1,727 → 1,729**. `fuzz/pcre.fcyr` builds 3,000 well-formed nested patterns and checks spans, step
  counts and starts; 165 fail on 1.2.3.
- Against PCRE2 10.50, 240,000 random pattern / subject pairs on 1.2.3 and on this release: 106 wrong answers became
  right and none that was right became wrong. What still differs is the atomic recursion ADR 0012 records, and a few
  group spans.
- The suite passes on x86_64, aarch64 (qemu and hardware), macOS (arm64 and x86_64 hardware), cx (cxvm) and as a PE
  under wine; the bundle compiles for agnos.
- `cyrius audit` exits 0 again: 1.2.2 and 1.2.3 had each added one over-long line and one undocumented function in
  `tests/`.

### Bench

Not measured: the box was shared with other builds. Per search, pcre does one clear of the loop slots where it did one
per start offset, and a call no longer scans the program; no other hot path changed. DCE smoke binary on 6.8.0: 8,704 B
for 1.2.3 and for this release.

### ABI summary

- No change: opcodes, error codes, entry points, limits and header layouts are 1.2.1's.

## [1.2.3] — 2026-12-19

Text that is not UTF-8 is read strictly, as the stdlib reads it from cyrius 6.7.23. **Pin: cyrius 6.7.23** (was
6.7.19), a released cyrius. The public API is unchanged. `dist/niyama.cyr` on its own needs 6.7.23 or later: its requires
block names four `lib/unicode/` files that release added.

### Fixed

- ⚠ **An overlong form is no letter.** re2, pcre, vim and fuzzy read a code point with the stdlib's `_uc_decode_utf8`,
  which took `C1 81` for `A`, so `\p{L}` matched it and `(?i)é` matched the overlong `É`: a filter could be passed a
  character under another spelling. The decoder is strict from cyrius 6.7.23 (the user's decision there, D6, 2026-12-19), and
  no engine source changes for it. What changes, on text that is not UTF-8 alone:
  - an overlong form, a surrogate and a value past U+10FFFF are one U+FFFD and one step a byte (they were one character);
  - a character cut short is one U+FFFD and one step for all the bytes it has (it was one a byte), so `^.$` matches
    `E2 82` in re2 and vim, and `^\P{L}$` does in pcre too, whose `.` is a byte;
  - a pattern's own bad bytes are read the same way in re2 and vim, and under `(?i)` in pcre;
  - fuzzy's NFD distance from `A` to `C1 81` is 6, where it was 0.

  bre reads bytes and is unchanged. A pattern may still hold bytes that are not UTF-8 (roadmap). `lib/niyama.cyr` as cyrius
  6.7.23 vendors it, 1.2.2, already answers so, for it runs on the same decoder.
- `\p{..}` and `(?i)` follow Unicode 18.0.0 (17.0.0), the stdlib's tables at this pin.

### Changed

- `tests/strict_utf8.tcyr` is new: 43 assertions over the five engines, 28 of them red on cyrius 6.7.19's stdlib.
- A comment in `src/fuzzy.cyr` named a stdlib helper that is gone; another there and one each in `fuzz/vim.fcyr` and
  `fuzz/re2.fcyr` gave the old step.

## [1.2.2] — 2026-12-12

The engines' lazy scratch outlives `alloc_reset()`. **Pin: cyrius 6.7.19** (was 6.7.18): the cx / agnos arm uses
6.7.19's `_alloc_unscoped` and heap-reset counts. The bundle's Requires gains `lib/mmap.cyr`. The public API is
unchanged.

### Fixed

- **A search after `alloc_reset()` no longer writes into the program's memory.** bre, re2, pcre, vim and fuzzy each
  set their matcher memo, queues and stacks up once with `alloc()` (47 lazy allocations, and the shared
  `_nfa_init` scratch) and kept them for the life of the process. `alloc_reset()` zeroed them and handed their
  memory to the program's next allocations while the engine still wrote there — measured at 1.2.1: 125 / 111 / 84
  / 33 planted words changed by a search through re2 / pcre / vim / fuzzy after a reset and a 2 MiB plant (cyrius
  `docs/development/issues/2026-12-11-niyama-matcher-memos-do-not-survive-alloc-reset.md` measured 696 bytes through
  bre). The scratch now comes from `_ny_keep` (`src/keep.cyr`, first in the bundle): a private anonymous mapping,
  which no reset touches, bounded by `ALLOC_MAX` as each `alloc()` was; on cx and agnos, which have no mapping, the
  global heap whatever `alloc_push` scope is open, and every lazy init asks `_ny_heap_resets()` whether a reset has
  taken it back since — the shape of cyrius 6.7.19's `lib/regex.cyr`. The bre / pcre backtrack stacks grow through
  `_ny_keep` too, and give the outgrown mapping back. Test: `tests/survives_alloc_reset.tcyr` (14 rows: each engine
  before and after a reset and a plant — the right offsets, no planted word changed); 9 / 14 at 1.2.1 (5 red),
  14 / 14 natively and on cx.

### Changed

- `src/keep.cyr` is new and listed first in `[lib] modules`; a program or test that includes the engine sources
  directly includes `lib/mmap.cyr` and `src/keep.cyr` before them (the tests do). `[deps] stdlib` gains `mmap`.

## [1.2.1] — 2026-12-05

The P(-1) sweep before the 1.3.0 band: a probe-driven security review of all
five engines ([audit](docs/audit/2026-12-05-audit.md)), the fixes that change
no answer, the 1.2.0 single-pass search ported to vim, and a required-literal
prefilter that takes the 2026-11-03 fixture's `line.*005` from 1.4 s to 60 ms.
The resolved kriya issues moved to `docs/development/issues/archive/`. The
decisions are in
[ADR 0014](docs/adr/0014-hardening-budgets-nesting-compile-scratch-literals.md).

It is a patch: no entry point, error code, opcode or header offset changes,
and every answer on valid input is unchanged except where noted below
(vim no longer starts a match inside a UTF-8 character). The review's
answer-changing findings are 1.3.0 scope, by the user's decision (roadmap
§ 1.3.0).

### Security

- **A step-limited match could run for tens of seconds inside its budget**
  (HIGH). Three places did unbounded work in one counted step:
  - bre's and pcre's backreference compare (up to the subject's length);
  - pcre's recursion-loop check, which walked every open construct.

  A compare now also costs one step per 32 bytes, checked before it runs.
  pcre keeps the innermost open recursion per group in a register that the
  MARK tag saves and restores, so the check is O(1).

  | Repro | 1.2.0 | 1.2.1 |
  |---|---|---|
  | bre `\(a*\)b.*\1c`, 240 KB | 26.3 s | 22 ms |
  | pcre `(a*)\1b`, 200 KB | 28.7 s | 99 ms |
  | pcre `(?<n>b)?a(?P>n)?(?R)?`, 100 KB | 39.6 s | 75 ms |

- **Deeply nested groups crashed re2 and pcre at compile time** (HIGH; the
  class of Go CVE-2022-24921). `(?:` emits no instruction, so nothing bounded
  the parser's recursion. About 20,000 levels in re2 and 14,100 in pcre ran
  the native stack out (SIGSEGV). Nesting is now capped at 1,000 in re2
  (RE2 / Go) and 250 in pcre (PCRE2), and deeper patterns are refused as
  `*_E_TOO_LARGE`.
- **fuzzy normalized a whole subject before checking its length** (HIGH),
  under `FUZZY_FLAG_UNICODE_NFD`.
  - A 90 MB subject asked for 2.16 GB and crashed.
  - A 1 MB subject was refused but kept 60 MB of heap.
  - Every non-ASCII search kept about 1 KB.

  NFD now runs on process-lifetime buffers and stops at the limit. It is
  byte-identical to stdlib `str_normalize(_, NFD)`, checked by a fuzz
  differential.
- **Unbounded heap growth** (HIGH; the v1.0.9 C2 class).
  - Every regex compile kept a full-size ~68 KB NFA, failed ones included:
    a per-keystroke compile grew the heap by that much per key. A compile
    now keeps 376–808 B for a small pattern, and a failed one keeps nothing.
  - `niyama_fuzzy_search` allocated 8 bytes per call.

### Fixed

- **vim search was quadratic in the line length.** `niyama_vim_search_at`
  restarted an anchored Pike run at every byte offset. It is now the 1.2.0
  single pass. Threads carry the offset their attempt began at, so with `\zs`
  a search still returns the attempt and group 0 still starts at `\zs`.
  - `a.*b` over 8,000 `a`: 1.09 ms; 1.2.0 was quadratic.
  - The fixture's `line.*005`: 6.1 s → 59 ms.
- **vim could start a match inside a UTF-8 character.** The per-offset loop
  tried continuation bytes, which decode as U+FFFD and step one byte, so
  `..$` matched at offset 1 of `€` and `\P{L}` at offset 1 of `é`. Seeds now
  land on codepoint boundaries, as in re2 since 1.2.0 and as vim itself does.
- **Repetition counts wrapped in re2, pcre and vim.**
  `a{18446744073709551617}` compiled as `a{1}`, and `(?C18446744073709551617)`
  as callout 1. Counts saturate, so these are refused.
- **Unchecked allocations.**
  - vim and pcre compile stored through an unchecked NFA `alloc()`.
  - vim's lazy init filled buffers before checking them.
  - The shared `_nfa_init` slot was never checked.
  - fuzzy compile returned a handle after its lazy init failed.

  Each now reports `*_E_TOO_LARGE` (fuzzy: `PATTERN_TOO_LONG`).
- **vim `last_error` stayed stale** when a top-level `\|` met a full program.
- **bre `last_error` / `last_step_count` leaked across calls** on the early
  returns (no NFA, a bad `from` / `len`).
- **Docs:**
  - `docs/api/README.md` listed the vim mode numbers in reverse.
  - ADR 0010 froze vim opcodes as 0–14; 15 and 16 have existed since
    v1.0.9.

### Changed

- **Required-literal prefilter** (bre, re2, vim). At compile time a pass
  finds the CHAR runs every match must contain: those no forward jump
  passes over. A Pike search or match answers -1 at once when its subject
  lacks one.
  - The run at the program's start is left to the first-byte skip.
  - bre's backreference matcher and pcre are not prefiltered.
- **A compile builds in scratch and publishes a right-sized NFA**
  (`_nfa_publish`). Header layout and offsets are unchanged; readers already
  used the header's offsets.
- **The Pike matchers fold their consuming opcodes into one copy-and-add
  site**, and skip the save copy when the target already has a thread.
- **Refactors.**
  - The bracket parsers' range test is one shared `_nfa_range_dash`
    (it was 9 copies).
  - Dead code removed: vim's BOUNDARY / NBOUNDARY matcher arms (nothing
    emits them since v1.0.9), an unused parameter in three engines, and a
    dead name scan in pcre.
  - Stale comments rewritten.
- **`dist/niyama.deps` lists 3 stdlib leaves, not 4** (`alloc string
  unicode`): fuzzy no longer calls `str_*`, so `cyrius distlib`'s
  compile-verify drops `str`. `dist/` regenerated (9,072 lines).
- **`cyrius audit` can gate.** Lint warnings 21 → 0 and undocumented
  public functions 150 → 0. Long bench literals are built at runtime,
  byte-identical.

### Deferred

To **1.3.0**, a minor with an ADR, by the user's decision. These change
answers on valid patterns or refuse patterns that compile today. Each has a
repro in the audit and a roadmap § 1.3.0 slot:
- group spans that survive a failed match / search (all four regex engines);
- unsupported escapes that compile as literals (re2 `^/admin\z` matches
  `/adminz`) — reject them;
- flavor bugs:
  - vim: very-magic operators, anchors inside groups, `\ze` / `\zs`
    spans, `\{-,m}`, Unicode `\<` `\>`, multibyte brackets;
  - re2: nullable-star extents;
  - pcre: `(?(N)` on an open group, `(?i)` backreferences, self-referencing
    backreferences;
  - bre: backslash inside `[...]`, `[[.a.]]`;
- strictness: invalid class ranges, open counts over 1,000, vim's plain `}`
  brace closer, `a**`.

### Tests / fuzz

- `cyrius test`: **1,031 → 1,157** assertions, all green.
  - Every suite gains an `*-alloc-exhaustion` group: `ALLOC_MAX` caps the
    lazy init, then the handle. On 1.2.0 the pcre, vim and fuzzy groups
    crash.
  - Each regex engine gains `*-hardening`: count saturation, the nesting
    caps, the step-charging and recursion repros sized so a regression
    hangs, and heap kept per compile.
  - bre, re2 and vim gain `*-required-literals`.
  - vim gains `vim-single-pass-search` and `vim-compile-errors`.
  - `tests/niyama.tcyr` asserts the CHAR / SAVE opcode parity the literal
    analysis relies on.
- `cyrius fuzz`: **1723 → 1727**.
  - `fuzz/vim.fcyr` runs the single pass against 1.2.0's per-offset loop
    in all four modes, with multibyte and invalid bytes.
  - `fuzz/fuzzy.fcyr` checks `_fuzzy_nfd` against `str_normalize` over 400
    strings; with the reorder removed, 84 differ.
- Scratch differentials against the 1.2.0 engines, run once, comparing
  offsets and all ten groups:
  - vim: 214,565 cases;
  - re2: 153,531, both modes;
  - bre: 300,000.

  No mismatch beyond vim's mid-codepoint starts.
- **Downstream**, scratch copies built against each dist, with identical
  results on 1.2.0 and 1.2.1:
  - cyim: 26 test files, 1,521 assertions.
  - kriya: 4 test files, 1,166 assertions; its `grep` / `nl` / `find`
    smokes, 360 / 136 / 536.

  kriya's own `grep -c` over the fixture: `line.*005` 1,593 → 135 ms,
  `[0-9][0-9]5 of` 1,064 → 165 ms.

### Bench

Same-boot, 5 interleaved rounds, medians of `avg`
([`docs/benchmarks.md`](docs/benchmarks.md) § v1.2.1), 64 rows:
- Median −1.5%, worst +4.6% (`bre_search_literal_miss`, 11 ns).
- Compiles: bre and vim −27% .. −41%, pcre −5% .. −11%.
- vim search: −41% .. −55%.
- `*_search_long_line_8k` and re2's DoS rows: −98.5% .. −99%.
- **`grep -c` over 300,000 lines** (the issue's fixture):

  | Pattern | bre | re2 | vim | GNU grep 3.12 |
  |---|---|---|---|---|
  | `line.*005` | 1,374 → 62 ms | 1,489 → 60 ms | 6,095 → 59 ms | 40 ms |
  | `[0-9][0-9]5 of` | 881 → 89 ms | 962 → 91 ms | 3,005 → 88 ms | 14 ms |
  | `fixture` | 202 → 198 ms | 209 → 206 ms | 1,367 → 201 ms | 10 ms |

- DCE smoke binary 328,968 B, unchanged.

### ABI summary

- No change. Opcodes: bre 0–16, re2 0–19, pcre 0–30, vim 0–16 (15 and 16
  since v1.0.9; the 1.2.0 entry's "vim 0–14" was wrong). Error codes and
  entry points: unchanged. Header layouts: unchanged. The required-literal
  block follows the existing regions and is located from the header's own
  offsets.

## [1.2.0] — 2026-12-05

Repairs the five gaps kriya filed against `niyama_bre` / `niyama_re2` on
2026-11-03 (`docs/development/issues/`), and moves the toolchain to cyrius
6.7.18. bre now reads the GNU operators instead of matching them as literal
characters, takes backreferences, follows POSIX/glibc's context rules for
`^` `$` `*`, and reports the leftmost-*longest* match. re2 gains an opt-in
leftmost-longest mode. A bre or re2 search is one linear pass: through 1.1.0
it restarted at every start offset and was quadratic in the line length.
The decisions are in
[ADR 0013](docs/adr/0013-bre-gnu-operators-backrefs-leftmost-longest.md).

It is a minor, not the 1.1.1 patch first planned. It adds entry points,
error codes and opcodes, and changes bre answers, which ADR 0010 allows only
outside a v1.x patch. Every existing number keeps its value.

### Security

- **bre / re2 search was quadratic in the line length — a CPU-exhaustion
  DoS on untrusted input** (HIGH on the audit scale). `search_at` restarted
  an anchored Pike run at every start offset, and each run could scan to
  the end. Seconds per line were enough to hold a `grep`-style caller:

  | `a.*b` over n × `a` (no match) | n = 2,000 | n = 4,000 | n = 8,000 |
  |---|---|---|---|
  | `niyama_bre_search_at`, 1.1.0 | 425 ms | 1,705 ms | 6,819 ms |
  | `niyama_re2_search_at`, 1.1.0 | 445 ms | 1,765 ms | 7,104 ms |
  | either, 1.2.0 | 1 ms | 1–2 ms | 3 ms |

  re2's contract is linear time on untrusted input (ADR 0003) — what
  daimon's pattern gates rely on — and its search entry points broke it.
  Both engines now run one O(L × m) Pike pass: a thread for the program
  start is seeded at each step behind every live thread
  (ADR 0013 § 4, [architecture 005](docs/architecture/005-pike-thread-order-is-start-order.md)).
  vim's search still has the per-offset loop; roadmap § Maintenance.

### Fixed

- **bre read `\+ \? \| \w \W \s \S \b \B` as literal characters** — a
  silent wrong answer at exit 0. `a\+b` matched `a+b` and not `aab`; kriya
  `grep -c` answered 0 on its four probe lines where GNU grep 3.12 answers
  2, 3, 4, 4 and 1. They are now the GNU operators (see **Changed**).
- **bre reported the leftmost-*first* match**, where POSIX requires the
  leftmost-longest: `a*\(ab\)*` on `ab` matched `a`, `x*\|b` on `b` matched
  the empty string.
- **bre misread the POSIX-literal `*` and a `^` that opens a group.** `^*`
  starred the anchor and matched every line, `\(*a\)` was a syntax error,
  and `x\(^a\)` matched a literal `^`. Now: `^*` matches a line starting
  with `*`, `\(*a\)` matches `*a`, and `^` after `\(` or `\|` is an anchor.
- **bre brace counts overflowed.** `a\{9223372036854775808\}` wrapped
  negative, slipped under the `> 1000` ceiling and compiled as a single
  `a`. Counts now saturate, so it is `BRE_E_TOO_LARGE`.
- **re2 could start a match inside a UTF-8 sequence.** The per-byte loop
  tried every byte offset: a lone continuation byte in a pattern (U+FFFD)
  matched at offset 1 of `é`. The single pass seeds on codepoint
  boundaries.
- **bre / re2 compile trusted their scratch.** A failed lazy init was
  overwritten by compile's own error reset, and the NFA `alloc()` was
  dereferenced unchecked; both are now `*_E_TOO_LARGE`. The lazy inits
  also stored through their pointers before checking them. (pcre and vim:
  roadmap § Maintenance.)

### Changed

- **bre is POSIX BRE plus the GNU operators** (ADR 0013 § 1):
  `\+` `\?` `\|`, `\w` `\W` `\s` `\S`, `\b` `\B`, `` \` `` `\'`, joining
  v0.7.0's `\<` `\>`; `\{,n\}` is `\{0,n\}`; quantifiers stack (`a**` was a
  syntax error). Context rules are glibc's — what GNU sed and `grep -o`
  apply: `^` is an anchor at the start of a branch (after `\(`, after
  `\|`) and a literal elsewhere; `$` is an anchor at the end and before
  `\)` / `\|`; an anchor takes no quantifier, and at a branch start or
  right after an anchor `*` `\+` `\?` are literals. `\{` with nothing to
  repeat stays `BRE_E_SYNTAX`; `\d` stays `d`.
- **bre accepts backreferences `\1`–`\9`** (ADR 0013 § 2, reopening
  ADR 0009's bre half — kriya's POSIX `grep`, `nl -b p` and `find -regex`
  are the consumer ADR 0009 said did not exist). A pattern with one runs on
  a step-limited backtracker over an explicit stack (pcre's shape,
  ADR 0012); every other pattern stays on the linear-time Pike VM. The
  backtracker is leftmost-longest. A group that did not take part fails the
  backreference; `\N` must name a group closed earlier in its branch
  (`BRE_E_BAD_BACKREF`); an exhausted budget or stack fails closed with
  `BRE_E_STEP_LIMIT` and no later start is tried.
- **bre is leftmost-longest** for `match` and `search`, on both matchers.
  Group extents among equal-length matches are the first in priority order
  — not yet POSIX's subexpression rule (roadmap § Maintenance).
- **re2 stays leftmost-first**, RE2's contract; `RE2_FLAG_LONGEST` opts in
  to leftmost-longest (see **Added**). Under it, `a|ab` on `ab` matches
  `ab`, as `grep -oE` does.
- **`niyama_bre_last_error()` reports the most recent compile, match or
  search**, as pcre's does since 1.1.0: a match or search sets `OK` or
  `BRE_E_STEP_LIMIT`.
- **Faster searches.** The single pass, a skip to the next occurrence of a
  required leading byte while no thread is live (with no seed planted at
  other bytes), and threads that copy only the save slots their pattern
  uses (2 per group plus group 0, not all 20). Every bre and re2 search
  and match row of the bench: −26% to −94% (see **Bench**).
- **Toolchain `6.7.5` → `6.7.18`.** `rm -rf lib && cyrius deps` re-vendored
  31 files (22 changed content), byte-identical to the 6.7.18 snapshot, and
  re-locked `cyrius.lock`; `deps --verify` clean. The pin move needed no
  source change and surfaced no new diagnostic. `dist/` regenerated:
  `dist/niyama.deps` unchanged (4 leaves), `distlib --check` current.
  cyrius 6.7.18's folded `lib/niyama.cyr` is byte-identical (body) to the
  1.1.0 `dist/`, so the cyrius refold from this tag picks all of this up.
- **Header layout (internal).** bre's NFA header grows 216 → 224 bytes for
  a flags word at 216; re2 stores its flags at 232 (in its existing
  256-byte header). Readers locate the regions through stored offsets.
- **Docs.** ADR 0002, 0003, 0009 (bre half superseded) and 0010 (surface
  tables and semantic invariants 2, 4, 5) carry dated 1.2.0 notes;
  `docs/api/README.md`, README, state.md and the roadmap follow. CLAUDE.md
  § Consumers lists kriya — it was missing, which is part of why these
  gaps reached this repo late. The five issues are marked resolved.

### Added

- `niyama_bre_set_step_limit(n)` (default 1,000,000, per call) and
  `niyama_bre_last_step_count()` (0 on the Pike path).
- `niyama_re2_compile_opts(pat, flags)` with `RE2_FLAG_LONGEST = 1`.
- Error codes: `BRE_E_BAD_BACKREF = 5`, `BRE_E_STEP_LIMIT = 6`
  (match-time), `RE2_E_INVALID_FLAGS = 9`.
- bre opcodes `WORDB = 12`, `NWORDB = 13`, `BOS = 14`, `EOS = 15`,
  `BACKREF = 16`.
- [ADR 0013](docs/adr/0013-bre-gnu-operators-backrefs-leftmost-longest.md)
  and [architecture 005](docs/architecture/005-pike-thread-order-is-start-order.md).
- Bench rows: `bre_search_long_line_8k`, `bre_search_alternation`,
  `bre_search_gnu_word`, `bre_backref_doubled`, `bre_backref_repeated_word`,
  `re2_search_long_line_8k`, `re2_search_alt_longest`.

### Deferred

Each has a roadmap § Maintenance slot:
- **vim's search** has the same per-offset loop; port the single pass.
- **POSIX subexpression rules** in bre (and re2 under `RE2_FLAG_LONGEST`):
  group extents among equal-length matches, and XBD 9.3.6's null-repetition
  rule in the backreference matcher, which changes an extent only for a
  backreference to a group repeated with a nullable body
  (`\([ab]*\)\+\1\{1,2\}` over `abaab`: 5 bytes; POSIX 4; glibc 0). The
  leftmost-longest issue named sub-match extents as its second step.
- **Constant factor against GNU grep**: `line.*005` over the 300,000-line
  fixture is 1.4 s here and 40 ms in GNU grep 3.12 — per-thread work, not
  the algorithm.

### Tests / fuzz

- `cyrius test`: **844 → 1,031** assertions, all green.
  - `tests/bre.tcyr` 123 → 271. New groups: `backrefs`, `backref-errors`,
    `backref-step-limit` (budget and stack ceiling, both failing closed),
    `gnu-operators` (with kriya's `grep -c` probe), `alternation`,
    `start-context`, `quantifier-stacking`, `leftmost-longest`,
    `single-pass-search` (20,000-byte subjects), `brace-count-saturation`.
  - `tests/re2.tcyr` 199 → 238: `re2-longest`, `re2-single-pass-search`.
  - Every example in the five issues is an assertion; the three
    `backref-rejection` assertions became backreference tests.
- `cyrius fuzz`: **1715 → 1723** (`fuzz/bre.fcyr` 215 → 221,
  `fuzz/re2.fcyr` 241 → 243). Each harness adds a 600-case differential
  that asserts only on a mismatch: the single pass against 1.1.0's
  algorithm (an anchored run per start offset; both re2 modes), bre's Pike
  VM against its backtracker on `P\(\)\N`, and re2's longest mode never
  moving the start or ending earlier. Run once at 60,000 cases per engine:
  no mismatch.
- **Against GNU sed 4.10** (glibc), 18,000 random cases plus 54 from the
  issues: every difference is the deliberate `\{` refusal, one glibc error
  (`[^a]*\B` on `ac acc` — an empty match at a word boundary), or the
  null-repetition divergence above (ADR 0013 § Verification).

### Bench

Same-boot, 5 interleaved rounds, medians of `avg`
([`docs/benchmarks.md`](docs/benchmarks.md) § v1.2.0):
- **Pin** (6.7.5 → 6.7.18, 1.1.0 source), 57 rows: mean **+0.16%**, range
  −1.6% .. +4.2%, nothing beyond ±5%.
- **Source** (1.1.0 → 1.2.0, 6.7.18): all 14 bre and re2 search / match
  rows −26% .. −94% (`bre_search_literal_hit` 22.7 → 1.3 µs,
  `re2_search_class` 121.6 → 14.8 µs, `re2_dos_optional_chain` match
  190.7 → 57.6 µs). The 7 compile rows −1.6% .. +3.1% (the new parser
  state). Two vim compile rows read +5.0% / +5.1% with byte-identical vim
  bench binaries on both sides — noise. pcre and fuzzy unchanged.
- **New rows**: `bre_search_long_line_8k` 1.05 ms and
  `re2_search_long_line_8k` 1.17 ms (1.1.0: 6.8 s / 7.0 s per call).
- **Per-line `grep -c` over 300,000 lines** (the issue's fixture):

  | Pattern | bre 1.1.0 | bre 1.2.0 | re2 1.1.0 | re2 1.2.0 |
  |---|---|---|---|---|
  | `line.*005` | 6,133 ms | 1,389 ms | 6,301 ms | 1,498 ms |
  | `[0-9][0-9]5 of` | 3,014 ms | 889 ms | 3,160 ms | 1,095 ms |
  | `fixture` | 1,382 ms | 205 ms | 1,378 ms | 212 ms |

- DCE smoke binary 328,936 → 328,968 B (+32 B, all of it the 6.7.18
  stdlib; DCE drops the engines from the smoke entry).

### ABI summary

- Opcodes: bre 0–16 (12–16 new); re2 0–19, pcre 0–30, vim 0–14 unchanged.
- Error codes: bre adds 5, 6 and reserves 2 (with 4); re2 adds 9.
- Entry points: +3 (`niyama_bre_set_step_limit`,
  `niyama_bre_last_step_count`, `niyama_re2_compile_opts`).
- Frozen invariants (ADR 0010): 2 (bre backref) and 5 (linear time) amended
  for bre's backreference path; 4 amended to name it beside pcre.

## [1.1.0] — 2026-10-08

The roadmap's v1.1.0: pcre's matcher keeps its backtrack state on an
explicit heap stack instead of the native one
([ADR 0012](docs/adr/0012-pcre-explicit-backtrack-stack.md)). That is the
complete fix for a wrong-result bug — past ~250 subject positions pcre gave
up, and a search then reported a later start than the leftmost — and the
release also makes the give-up condition honest where it can still occur.
The toolchain moves to cyrius 6.7.5, CI installs it through cyrius's
checksum-verifying installer, and fuzz and fmt now gate CI.

Every `niyama_<engine>_*` entry point, error code and opcode number is
unchanged. It is a minor because pcre's answers change wherever 1.0.13
depended on its depth bound, and because one frozen capacity row of
ADR 0010 — "pcre depth-limit 256" — no longer exists.

### Fixed

- **pcre: matching depth grew with the subject, so long subjects gave
  wrong answers.** `_pcre_match_run` recursed natively on every SPLIT and
  SAVE, and the 256-frame bound (`PCRE_MAX_DEPTH`) turned any quantifier that
  had to cover more than ~250 positions into a false negative — or, through
  `search`, a wrong match start:

  | Pattern, subject | 1.0.13 | 1.1.0 |
  |---|---|---|
  | `a*$`, 300 × `a` | no match | match |
  | `(a){200}`, 200 × `a` | no match | match, group 1 = (199, 200) |
  | `.*z`, 300 × `a` + `z` | search → **46** | search → 0 |
  | `a+z`, 300 × `a` + `z` | search → **45** | search → 0 |
  | `(?=a*z)a`, 1000 × `a` + `z` | search → **746** | search → 0 |
  | `^a*z$`, 1000 × `a` + `z` | no match | match |
  | `a(?R)?b`, 400 × `a` + 400 × `b` | no match | match |

  The matcher is now one loop over a process-lifetime stack; how far it can
  backtrack depends only on the step limit (see **Changed**).
- **pcre: `PCRE_E_DEPTH_EXCEEDED` never reached a caller, and `search` did
  not fail closed.** 1.0.9 documented the code as readable through
  `niyama_pcre_last_error()` after a match or search, but the matcher wrote
  `_pcre_err` and `last_error()` read `_pcre_last_err`, which only compile
  writes — so it always said `PCRE_E_OK`. `niyama_pcre_search_at` also
  treated a start that gave up as one that cannot match and moved on to the
  next. Now `match` and `search_at` publish their error when they end, and
  `search_at` stops at a start that gave up and returns -1. With the heap
  stack the condition is its ceiling — out of reach under the default step
  limit, but still reachable with a raised limit or a refused allocation.
  A match on a 0 handle runs nothing, so a failed compile's code survives it.
  The 2026-09-08 audit's "mitigated for v1.0.9" claim carries a dated
  correction.
- **The smoke binary called itself 1.0.12.** `src/main.cyr` hardcoded the
  banner version; it now prints `CYRIUS_PKG_VERSION`, which `cyrius build`
  resolves from `cyrius.cyml` (the `VERSION` file), with every write length
  computed.

### Changed

- **pcre: the explicit backtrack stack (ADR 0012).** One 8-byte word per
  entry — CHOICE (resume point), UNDO (restore one save slot), or a
  three-word MARK opening a lookaround, atomic group or recursion — instead
  of a native frame and a 160-byte save snapshot at every SPLIT.
  - **Bounds.** An instruction pushes at most three words, so a match holds
    at most 3 × the step limit: ~24 MB under the default 1M, below the 2^24-
    word (128 MB) ceiling. The step limit stays the only DoS bound.
  - **Allocation.** 32 KB from `_pcre_lazy_init`, doubled when full, never
    allocated per call or per backtrack point: 50 repeated 20,000-byte
    searches allocate 0 bytes after the first.
  - **Semantics.** Each construct keeps the recursive matcher's contract:
    atomic, positive-lookaround and atomic captures kept, recursion and
    negative-lookaround captures discarded, `\K` scoped to a lookaround.
    Step accounting is unchanged — one step per instruction: over 514,804
    random runs that stayed under 256 steps, every count is identical.
  - **Empty iterations end their loop.** The depth bound was also the only
    thing stopping a quantified body that matches the empty string. An
    iteration that matched empty now ends the loop and matching goes on
    from its exit with that iteration's captures, PCRE's rule. Only loops
    whose body *can* match empty are checked (a compile-time analysis), so
    `.*`, `a+` and `[a-z]+` pay nothing. `(a*)*b` against `"aab"` matches in
    22 steps (1.0.13: 516 steps, by falling back from the depth bound;
    without the rule: no match after 1M steps).
  - **A recursion that re-enters its group at the same position fails that
    branch** (`(?R)?a`). PCRE2 stops the same case with
    `PCRE2_ERROR_RECURSELOOP`; niyama has no such code, so the branch fails
    as the depth bound's fallback made it fail.
  - **Answers that changed.** A differential run of the 1.0.13 matcher
    against this one — 21,000 random patterns × 16 subjects, match and
    search, captures compared — changed only answers 1.0.13 gave up on at
    the step limit, answers to patterns PCRE2 rejects or stops with
    `RECURSELOOP`, and answers where 1.1.0 now equals PCRE2 10.49 and 1.0.13
    did not. On short subjects 1.0.13's empty loops had used up the depth the
    rest of a pattern needed: `(?<!.)*b??` against `"ba"` ended at 1 (PCRE2
    and 1.1.0: 0), and `z??(?=[^a]|a*((?<!ab)?))*` against `"a"` captured
    group 1 at (0, 0) (PCRE2 and 1.1.0: (1, 1)).
  - **Faster.** 13 pcre bench rows, same-boot A/B: mean −22.1%, median
    −27.1%, none slower beyond the ±5% noise margin (see **Bench**).
- **Toolchain `6.6.18` → `6.7.5`.** `rm -rf lib && cyrius deps` re-vendored
  31 files and re-locked `cyrius.lock` (`deps --verify` clean). No niyama
  source change was needed for the pin; the pin move surfaced no new
  diagnostic. `dist/` regenerated by the 6.7.5 `cyrius distlib`: the
  sidecar still names the same 4 leaves (`unicode alloc string str`) and
  the requires block is unchanged; `distlib --check` reports it current.
- **CI installs the toolchain through cyrius's `install.sh`**, fetched from
  the pinned tag (not `main`), under `set -eo pipefail`. It refuses a
  tarball whose published `.sha256` is missing or wrong and verifies the
  signed `SHA256SUMS` when a trusted verifier is present; the old step
  unpacked the tarball unchecked. Both workflows.
- **CI gates on `cyrius fuzz` and `cyrius fmt --check`** (every source under
  `src/`, `tests/`, `fuzz/`); `cyrius lint` runs as an advisory step; a new
  step fails if the smoke banner stops naming `VERSION`. CLAUDE.md's CI
  section, which described lint and fuzz steps that did not exist, now
  matches the workflow.
- **Docs.** ADR 0010's depth-limit row and ADR 0004's depth-counter note
  point to ADR 0012; `docs/api/README.md` states the stack's limits and the
  match-time `PCRE_E_DEPTH_EXCEEDED`; README's "Known limitation" is gone.
  CLAUDE.md § Cyrius Conventions no longer claims locals are
  function-scoped — on 6.7.5 a `var` is scoped to its block — or that a
  `break` past a `var` is unreliable.
- **cyrius's security ledger renumbering (2026-10-08).** The cyrius ids this
  repo cited are rewritten: 1.0.12's CVE-44 is CYRIUS-2026-0007, its CVE-45
  is the file-marker forge bug, and the roadmap's CVE-21 is the
  release-integrity hardening item.

### Removed

- `PCRE_MAX_DEPTH` and `_pcre_depth_limit` (the retired bound), with the
  internals they sized: `_pcre_snap_pool`, `_pcre_recurse_stop_pc`,
  `_pcre_saves_snapshot` and `_pcre_saves_restore`. None is part of the
  ADR 0010 API listing, and nothing in the ecosystem outside niyama and its
  vendored copies names any of them (searched every repo under `~/Repos`).

### Added

- [ADR 0012](docs/adr/0012-pcre-explicit-backtrack-stack.md) — the stack's
  design, bounds, loop rules, the differential check and the alternatives
  rejected.

### Tests / fuzz

- `cyrius test`: **776 → 844** assertions (`tests/pcre.tcyr` 225 → 293), all
  green. New groups: `pcre-long-subject` (300 / 1,000 / 10,000-byte
  subjects, every scoped construct across them, `(?R)` 400 deep),
  `pcre-empty-iteration` (expected values from PCRE2 10.49, each with a step
  bound), `pcre-recursion-loop`, `pcre-depth-fail-closed` (the ceiling,
  lowered through the internal `_pcre_bt_limit` so a 300-byte subject
  reaches it), and `pcre-bt-stack-no-per-call-alloc`. On the 1.0.13 matcher
  22 of the new assertions fail; with the two loop rules switched off, 25.
- `cyrius fuzz`: **1689 → 1715** (`fuzz/pcre.fcyr` 250 → 276): random
  patterns over 300 – 1,323-byte subjects — under the default ceiling no
  search reports `PCRE_E_DEPTH_EXCEEDED`, and a reported start is found
  again by `search_at` from it — and known answers over 1,000 `a`s, five of
  which the 1.0.13 matcher gets wrong.
- The pcre suite and fuzz harness also pass built for aarch64 (under
  `qemu-aarch64`) and as a PE binary (under `wine`).

### Bench

Same-boot, 5 interleaved rounds, medians of `avg`
([`docs/benchmarks.md`](docs/benchmarks.md) § v1.1.0):
- **Matcher** (6.7.5, recursive → explicit stack), 13 pcre rows: mean
  **−22.1%**, median **−27.1%**, range −49.4% .. +2.8%. `pcre_lookahead`
  121.4 → 61.4 µs, `pcre_dos_bounded` 1.89 → 1.05 ms,
  `pcre_search_alt` 39.7 → 22.4 µs.
- **Pin** (6.6.18 → 6.7.5, same source), 57 per-engine rows: mean −1.34%,
  range −5.5% .. +3.3%, nothing slower beyond ±5%.
- DCE smoke binary 328,072 → 328,936 B (+864 B), all of it the 6.7.5
  stdlib; the `CYRIUS_PKG_VERSION` banner nets 0 B at `VERSION` 1.1.0.

### ABI summary

- Opcodes: pcre 0–30, numbering and encodings unchanged. A loop whose body
  can match empty carries a loop id in the previously unused `small` field
  (bits 8..21, plus bit 22 for `X+`) of its SPLIT / JMP — internal, no
  frozen value moves.
- Error codes: unchanged. `PCRE_E_DEPTH_EXCEEDED = 12` now means the
  backtrack stack's ceiling and is reported by `niyama_pcre_last_error()`.
- Frozen capacity: "pcre depth-limit 256" retired (ADR 0012); every other
  row of ADR 0010 is unchanged. Internal: NFA header offset 232 holds the
  program's loop count.

## [1.0.13] — 2026-10-06

Toolchain pin and `dist/` regeneration for the cyrius 6.6.18 sibling wave.
There are no engine source changes: the `niyama_<engine>_*` surface is
untouched (frozen per ADR 0010).

### Changed

- **Toolchain `6.6.6` → `6.6.18`.** `cyrius deps` re-vendored `lib/` and
  re-locked `cyrius.lock` under the new pin (31 files, `deps --verify`
  clean). No niyama source change was needed.
- **`dist/` regenerated by the 6.6.18 `cyrius distlib`.** 6.6.18 derives the
  sidecar from the compile-verify fixpoint alone, so it names exactly the
  stdlib leaves the bundle needs instead of unioning in the whole
  `[deps] stdlib` declaration.
  - `dist/niyama.deps` before: `string fmt alloc io vec str syscalls assert
    unicode` (9 leaves).
  - After: `unicode alloc string str` (4 leaves).
  - Dropped: `fmt`, `io`, `vec`, `syscalls` and `assert` — none is
    referenced by the bundle. A consumer that relied on niyama's sidecar to
    vendor one of them must now declare it in its own `[deps] stdlib`.
- **Every bundle now carries a compile-verified requires block.**
  `dist/niyama.cyr` opens with `# Requires (compile-verified; the leaves of
  dist/niyama.deps):` and one `include "lib/…"` per leaf, the `unicode`
  family expanded to its members. `include "dist/niyama.cyr"` alone now
  compiles; under 1.0.12 a raw include failed with
  `undefined variable 'NFD'`. A `cyrius deps` consumer is unaffected:
  include-once is keyed on the literal path it already auto-prepends.
  `cyrius distlib --check` reports the bundle current.

### Added

- **`tests/niyama_raw_include.tcyr`** — includes only `dist/niyama.cyr` and
  `lib/assert.cyr`, compiles a BRE pattern and asserts a match and a
  non-match (3 assertions). `cyrius test` runs it, but `cyrius test`
  auto-prepends `[deps] stdlib` and so passes against the old bundle too.
  CI therefore also builds it with `cyrius build --no-deps` and runs it
  (new *Raw-include check* step). Measured: the `--no-deps` build fails
  against the 1.0.12 bundle (exit 1; undefined `str_len`, `_uc_emit_utf8`,
  `NFD` and others) and passes against this one.

### Tests

- `cyrius test`: 7 `.tcyr` files plus the `[build].test` entry, 773 → 776
  assertions, all green.

## [1.0.12] — 2026-09-23

Toolchain and dependency refresh. There are no engine source changes: the
`niyama_<engine>_*` surface is untouched (frozen per ADR 0010), and
`dist/niyama.cyr` is byte-identical to 1.0.11 except its version header.

### Changed

- **Toolchain `6.6.2` → `6.6.6`.** This time the bump changes the compiler,
  not just metadata. The wrapper re-execs the pinned version, which uses its
  own `cycc` (measured: `cyrius build -v` under the 6.6.2 pin reports
  `~/.cyrius/versions/6.6.2/bin/cycc`). No niyama source change was needed.
  6.6.6's headline fixes don't reach niyama:
  - Windows `O_APPEND` / `O_TRUNC`: niyama has no open flags outside
    vendored `lib/`.
  - The `#@file` marker forgery against `private` (cyrius's file-marker
    forge bug, a `private`-visibility bug rather than a security
    vulnerability): niyama declares nothing `private`.
  - CYRIUS-2026-0007, the cyrius installer's fixed `/tmp` staging: CI
    doesn't use the installer.
- **`lib/` wiped and re-vendored with `cyrius deps`.** It went from 110 to 30
  files, all byte-identical to `~/.cyrius/versions/6.6.6/lib`.
  - The old 110-file tree was a whole-snapshot copy, which is what
    `cyrius update` produces for a project with no git deps. 30 is exactly
    what CI's `cyrius deps` vendors: the 25 files behind the 9 declared
    leaves plus transitive `atomic`, `fnptr`, `result`, `args_agnos` and
    `args_macos`.
  - Undeclared modules such as `bench.cyr` still resolve from the pinned
    snapshot.
  - Changed modules niyama includes: `io` (rewritten; now includes `fmt` and
    `string` itself), `bench` (6.6.5 min/max rule — see Bench), `assert`
    (now includes `vec`), `alloc` (plus a new `alloc_cx`), `fmt`, `string`,
    `vec`, `fnptr`, and the `syscalls*` leaves (aarch64 `SYS_UNLINKAT` 35 →
    263, which is why 6.6.5 says to re-run `cyrius deps` at the bump).
  - `str` and `unicode/*` are unchanged. The one exception,
    `unicode/_normalize_data.cyr`, changed only in a comment.
- **`cyrius.lock` is a real lock now.** It replaces the comment-only stub
  (1.0.3) with 30 sha256 lines plus a `cyrius 6.6.6` pin trailer. It matches
  what `cyrius deps` writes, and all 30 hashes match the `lib/` of the 6.6.6
  release tarball CI downloads.
  - **The stub's reason is gone.** The 0-byte truncation it worked around was
    fixed in cyrius 6.0.2.
  - **The stub had stopped surviving anyway.** On 6.6.x every `build`, `test`,
    `bench`, `fuzz`, `distlib` and `audit` run rewrites it; this release's
    `cyrius distlib` did. So `--no-lock` in CI protected nothing.
  - **A committed lock is a real check.** One stamped with the pin is left
    alone. Under an unchanged pin, `cyrius deps` refuses a stdlib snapshot
    that disagrees with it (the cyrius 6.6.4 guard). Measured: one flipped
    hash gives `refusing to vendor or re-lock this leaf`, exit 1, with or
    without `--no-lock`.
- **CI and release resolve deps with `cyrius deps` + `cyrius deps --verify`**
  instead of `cyrius deps --no-lock`. `--verify` measured: 30 verified on a
  clean tree; one tampered `lib/str.cyr` gives `1 failed`, exit 1.
- **GitHub Actions moved to their Node 24 majors:**
  - `actions/checkout` v4 → v7
  - `actions/upload-artifact` v4 → v7
  - `actions/download-artifact` v4 → v8
  - `softprops/action-gh-release` v2 → v3

  GitHub removed the Node 20 action runtime from hosted runners on
  2026-09-23, and every tag the workflows used was a Node 20 action. No
  inputs changed, because none of the v5–v8 breaking changes touch how
  niyama uses these actions. The upload v7 / download v8 pair must move
  together: v8 unzips only an artifact with a zip Content-Type, and v7 is
  the version that writes it. vidya made the same migration first.
  - Both workflows were replayed step by step against the working tree, in a
    clean `HOME` with the real 6.6.6 tarball. The release job produced the
    full asset set: source tarball, bundle, x86_64 and aarch64 binaries,
    lock, and SHA256SUMS.
- `dist/niyama.cyr` regenerated via `cyrius distlib`: 7295 lines,
  header-only diff. `dist/niyama.deps` unchanged (9 stdlib leaves).
- **`docs/development/roadmap.md` is forward-looking only now.** The shipped
  M0–M5 narrative is gone; CHANGELOG 0.1.0 – 1.0.0 is its record. What remains:
  - v1.1.0: the pcre heap backtrack stack
  - open v1.0.x maintenance items
  - post-fold extension candidates
  - the deferral rule and out-of-scope list

  CLAUDE.md's roadmap pointers were updated to match. The five ADR
  references to "roadmap.md — M*n* acceptance criteria" (0002–0006) now
  point to CHANGELOG § 0.2.0 – 0.6.0, and
  `git show 1.0.11:docs/development/roadmap.md` still has the original text.
- **README rewritten as a current landing page.** The old one described
  0.6.0: a "Next: M4.5 → M5 → v1.0" status, a stdlib fold still in the
  future, and consumers still "planned". It now covers, per the
  first-party documentation standard's *what / why / quick start / build*:
  - an engine table, with each engine's refusals and the pcre depth
    limitation;
  - a **Using niyama** section;
  - the fold told as history (ADR 0011);
  - current consumers: cyim active on all five flavors, and the AGNOS
    kernel as consumer #2;
  - the full build / test / fuzz / bench / distlib loop;
  - a docs index.

  Volatile numbers (version, pin, counts) are linked to `state.md` rather
  than repeated. The usage example was compiled and run against both the
  folded `lib/niyama.cyr` and a vendored `dist/niyama.cyr`, extracted
  straight from the README text; it prints `2026`.

### Fixed

- **The aarch64 release binary hadn't shipped since 1.0.2.** `release.yml`
  gated the cross-build on `$HOME/.cyrius/bin/cc5_aarch64`. cyrius 6.0.0
  renamed that binary `cycc_aarch64`, and the old name survived only as a
  symlink created by cyrius's `install.sh`, which niyama's install step never
  runs.
  - From the 6.0.1 pin (1.0.3) on, the step printed a warning and passed, so
    GitHub releases 1.0.3 – 1.0.11 have no `niyama-*-aarch64-linux` asset
    (1.0.1 and 1.0.2 do).
  - The gate now tries `cycc_aarch64`, `cycc-native-aarch64` and
    `cc5_aarch64` in turn, following vidya. A failed cross-build falls back
    to x86_64-only with a warning.
  - Verified at 6.6.6: a 573,400-byte static aarch64 ELF that runs under
    `qemu-aarch64`.
- Removed a dead `cp "$CYRIUS_DIR/scripts/cyrius" …` from release.yml's
  install step. The toolchain tarball has no `scripts/` directory, in 6.6.2
  and 6.6.6 alike, and `bin/cyrius` already arrives with `bin/*`.

### Corrections

- **Test totals have been overstated by 6 since 1.0.9.** `cyrius test` runs
  6 files / **773** assertions, and did at 1.0.10 and 1.0.11 too.
  - 1.0.10's "779" and 1.0.9's "747" (really 741) added the trailing
    `6 passed, 0 failed` line, which counts files, to the assertion counts.
  - The per-file counts in `state.md` were always right; only the sum was
    wrong. Fuzz's 1689 is correct.
- **The pin is no longer advisory.** 1.0.8's "the pin is advisory for
  compiler selection" was true for its 6.5.29 pin: pinned wrappers older
  than 6.5.44 ran the *current* `cycc`. `state.md` then carried it forward
  as a general rule. From 6.5.44 on, the pinned wrapper uses its own `cycc`;
  measured here under both the 6.6.2 and 6.6.6 pins.
- **`cyrius audit` isn't broken, but it exits 1.** CLAUDE.md said
  "known-broken from 5.8.65". On 6.6.6 it runs its full sweep (fmt, lint,
  docs, tests, bench), but any lint warning or undocumented public function
  sets exit code 1, and niyama has 23 and 150.
  - fmt has been clean since 1.0.11.
  - The undocumented count rose from 141 to 150 on identical source because
    cyrdoc now reads whole files. It used to stop at 64 KB, and
    `src/pcre.cyr` is 89.7 KB.
  - Tracked in the roadmap.
- **The 1.0.8 `description`-truncation note didn't reproduce.** On 6.6.6,
  `deps`, `build`, `test`, `fuzz`, `bench`, `lint`, `distlib` and
  `deps --verify` in this tree all left `cyrius.cyml`'s description
  byte-identical.

### Deferred

Pinned in `docs/development/roadmap.md` § Maintenance — v1.0.x open items:

- CI runs build + test only. The lint and fuzz steps CLAUDE.md § CI/Release
  describes don't exist.
- `cyrius audit` exit code (above).
- CI's toolchain install downloads with `curl` and never checks the
  published `.sha256` or signature.

### Tests / fuzz

- No change. `cyrius test`: 6 files / **773** assertions. `cyrius fuzz`:
  5 harnesses / **1689** assertions, plus the zero-assertion
  `tests/niyama.fcyr` scaffold. 0 failures under both pins.
- All 6 bench harnesses compile and run against the 30-file `lib/`.

### Bench

- **No regression.** This was a same-boot, interleaved A/B, 5 rounds per
  side, comparing the complete old state (6.6.2 compiler + stdlib) with the
  new one (6.6.6 compiler + stdlib).
  - Across 58 rows: mean **−0.16%**, median **−0.13%**, range −4.0% .. +3.4%.
    **Zero rows** moved beyond ±5%.
  - Only `avg` is compared, because 6.6.5 changed `bench.cyr`'s min/max
    (a window must clear a resolution bar before it can set an extreme).
  - Full table: [`docs/benchmarks.md`](docs/benchmarks.md) § v1.0.12.

### Toolchain notes

- **DCE binary: 323,432 B → 323,624 B (+192 B).** Non-DCE: 401,256 B →
  405,544 B. The engine sources are byte-identical; the growth comes from the
  6.6.6 stdlib and 6.6.5's 2-byte padding at odd-depth x86 call sites.
- `cyrius lint` is unchanged: the same 11 long-line warnings in `src/`.
- cyrius 6.6.6 vendors niyama **1.0.11** as `lib/niyama.cyr`, with a body
  byte-identical to this repo's `dist/`.

## [1.0.11] - 2026-09-12

### Changed

- **Toolchain `6.6.0` → `6.6.2`.** No source change: this repo was already on the
  value form, so the flip cost it nothing. Re-verified on every surface it ships —
  build, tests, and any bench/fuzz/distlib target, including every
  `[lib.<profile>]` bundle.

## [1.0.10] — 2026-09-08

Refactor release: the cross-engine duplication that v1.0.9's audit
identified but deferred. **No behaviour change** — no engine semantics, no
error codes, no public surface. 779 assertions and 1689 fuzz assertions
pass unchanged, and no benchmark row moved.

### Added

- **`src/nfa_edit.cyr`** — shared NFA-blob edit primitives, the first new
  module since v0.8.0. All four regex engines compile to the same
  instruction-blob shape (flat 16-byte instructions; opcode in bits 0-7,
  small operand in 8-31, arg1 in 32-63, arg2 in word1), and each had grown
  its own byte-identical copy of the primitives that edit it. The module
  takes `instr_base` explicitly rather than reading an engine global, which
  is the only reason the code can be shared at all.

  It is concatenated **first** in `cyrius.cyml [lib] modules`, ahead of
  `posix_classes`, and is included before the engine in the 12
  test/fuzz/bench files that pull in a *regex* engine — Cyrius is
  single-pass, so a module may only reference symbols defined earlier. The
  three `fuzzy` harnesses do not include it: fuzzy is the one engine with
  no instruction array at all (Levenshtein DP), so it references nothing in
  the module.
  **Consumers of `dist/niyama.cyr` are unaffected**: the bundle is still one
  file, and `dist/niyama.deps` is unchanged (9 stdlib leaves).

### Changed

- **Six primitives went from four implementations to one**, two from four
  to two. The per-engine `_<engine>_*` entry points remain as thin
  delegates, so **all ~183 call sites and the per-engine naming are
  untouched** — the same pattern v1.0.9 used for `_at_word_char`.

  | Primitive | Before | After |
  |---|---|---|
  | `_shift_right` | 4 copies | 1 |
  | `_patch_arg1` | 4 copies | 1 |
  | `_patch_arg2` | 4 copies | 1 |
  | `_tmpl_save` | 4 copies | 1 |
  | `_lit_byte` (escape decoder) | 4 copies | 1 |
  | class-bitmap zeroing | 4 copies | 1 |
  | `_shift_targets_one` | 4 copies | 2 |
  | template target relocation | 4 copies | 2 |

- **pcre keeps its own `_shift_targets_one` and `_tmpl_append`, on
  purpose.** bre/re2/vim carry exactly two branch-carrying opcodes (JMP,
  SPLIT); pcre adds LOOKAHEAD, NLOOKAHEAD, ATOMIC, LOOKBEHIND and
  NLOOKBEHIND — all with a pc in arg1 — plus COND, whose arg1 is a *group
  index* that must not move while its arg2 is the pc. Sharing that would
  need a per-engine branch-opcode predicate, which buys less than it costs.
  Both functions now carry a comment saying so, so the next reader does not
  re-derive it.

- Two responsibilities deliberately stayed with the engines rather than
  moving into the shared module, because only the engine knows them:
  the `MAX_INSTRS` ceiling check before a shift (added in v1.0.9 for the
  CRITICAL heap overflow) and the `MAX_CLASSES` bound, each of which sets a
  per-engine error code. `_nfa_lit_byte` likewise returns `0 - 1` on a
  truncated escape and lets each engine map that to its own SYNTAX
  constant.

- **Correction to the v1.0.9 CHANGELOG.** That entry stated the reviewer's
  claim of "four byte-identical `_lit_byte` copies" was "not accurate."
  That was wrong, and the reviewer was right: normalising only the
  `_<engine>_` function prefix left the error-constant *names* differing
  (`BRE_E_SYNTAX` vs `RE2_E_SYNTAX`), which looked like a real difference.
  Normalising the engine prefix too shows all four are byte-identical.
  Same for `_shift_right`, `_patch_arg1`, `_patch_arg2`, `_tmpl_save` and
  `_alloc_class`; `_shift_targets_one` and `_tmpl_append` are identical
  across bre/re2/vim with pcre genuinely extended.

### Size

- **Code lines (excluding comments and blanks): 5293 → 5178, −115.**
  Per file: bre −67, re2 −67, vim −67, pcre −30, and +116 for the new
  shared module.
- Raw line count is **+37**, because `src/nfa_edit.cyr` carries the
  blob-layout and ordering documentation that four anonymous duplicate
  copies never had. The reduction that matters is implementations per
  primitive, not lines.
- `dist/niyama.cyr`: 7258 → 7295 lines. DCE binary unchanged at 323 432 B.

### Tests / fuzz

- `cyrius test` 6 files / **779 assertions** (was 747; **+32**), 0 failures.
  `tests/niyama.tcyr` was a 2-assertion scaffold; it is now the home for
  **cross-engine invariants** — the assumptions no single-engine suite can
  see:
  - Every engine's `OP_JMP` and `OP_SPLIT` equal `NFA_OP_JMP` /
    `NFA_OP_SPLIT`. The shared relocation code identifies branch
    instructions by those numbers, so renumbering an engine would make it
    treat the wrong instructions as branches and emit a corrupt program.
    This pins the invariant instead of leaving it to be discovered as a
    miscompile.
  - `MAX_CLASSES` is 64 in all four (the shared bitmap zeroing strides 32
    bytes).
  - The shared escape decoder produces identical results through all four
    engines (`\t`, `\n`, `\r`, `\f`, `\v`).
  - The shared blob-edit path still compiles correct programs for the `?`,
    `*`, alternation and `{n,m}` shapes that drive it.
- `cyrius fuzz` 5 harnesses / **1689 assertions**, 0 failures (unchanged).

### Bench

- **No movement.** 53 rows, **0 over ±5%**, mean **+0.68%**, median +0.64%,
  worst +3.5% (`fuzzy_compile_default` — and fuzzy does not use
  `nfa_edit` at all, so that row is the measurement noise floor). The
  delegate indirection costs nothing measurable; the primitives it wraps
  are compile-time, not matcher-hot.


## [1.0.9] — 2026-09-08

P(-1) hardening pass: audit, refactor, optimization and security sweep.
**One CRITICAL and eight HIGH findings, all fixed.** Full report in
[`docs/audit/2026-09-08-audit.md`](docs/audit/2026-09-08-audit.md).

Method note: the review ran as a 6-dimension parallel pass followed by an
adversarial refutation pass (32 raw findings, 3 refuted, 29 confirmed).
Every finding below was independently reproduced with a compiled probe
against the real source before a repair was written, and each repair was
re-measured after. Two findings the reviewers confirmed were rejected on
measurement — see **Measured and rejected**.

### Security

- **CRITICAL — heap out-of-bounds write via a crafted pattern.**
  `_<engine>_emit_raw` is the only place enforcing `MAX_INSTRS`, but the
  quantifier and alternation paths grow the program with
  `_<engine>_shift_right` and then increment `_instr_n` directly. The `?`
  branch performs no emit afterwards, so nothing checked the ceiling.
  Pattern `"(?:" × 400 + "a" × 4095 + ")?" × 400` drove `_pcre_instr_n` to
  **4496** against `MAX_INSTRS = 4096` — 6 400 bytes past the instruction
  region, through the class bitmaps and name table and out of the 68 200-byte
  NFA allocation entirely. Leaked instruction words were then observed
  inside a subsequent `alloc()` result. `niyama_pcre_compile` still returned
  0 with `TOO_LARGE`, so the API looked correct while the heap was already
  corrupt — which is why 661 tests missed it. Fixed with a ceiling check at
  all **16** shift-based growth sites (bre 2, re2 4, pcre 5, vim 5).
  `instr_n` now stops at exactly 4096. Present in re2, the engine daimon
  uses as a DoS-safe gate on untrusted input.
- **HIGH — three unbounded, unreclaimable heap-growth sites.** `alloc()` is
  a bump allocator whose only reclaim (`alloc_reset()`) invalidates every
  outstanding pointer, so a library holding caller-visible handles can never
  call it; every per-call `alloc()` is a permanent leak.
  - `_<engine>_pike_run` allocated two 160-byte scratch arrays **per start
    position** of a search. Measured on re2, pattern `Z`, 20 000-byte
    subject: **6 400 320 B → 0 B** (exactly 320 B per input byte).
  - pcre's backtracker allocated a 160-byte snapshot at every executed
    SPLIT / LOOKAHEAD / NLOOKAHEAD / LOOKBEHIND / RECURSE, bounded only by
    the 1M step limit. Measured on `(a+)+b` over 24 `a`s:
    **45 715 840 B → 0 B**.
  - `_pcre_run_at` allocated the top-level saves array per start offset.
  All three hoisted to process-lifetime buffers in `_<engine>_lazy_init`;
  pcre's snapshots became a depth-indexed pool sized
  `(PCRE_MAX_DEPTH + 2) × PCRE_MAX_SAVES × 8`.
- **HIGH — the catastrophic-backtracking guard was (len+1)× weaker than
  documented.** `_pcre_run_at` reset `_pcre_step_count = 0` on entry and
  `niyama_pcre_search_at` calls it once per start offset, so a search's real
  budget was `step_limit × (len + 1)` — 4 billion steps on a 4 KB subject,
  not the documented 1 000 000. The reset moved to a new
  `_pcre_begin_match()` called once per public entry point.
  `niyama_pcre_set_step_limit()` / `_last_step_count()` unchanged.
- **LOW — `from` was never validated** on any of the four
  `niyama_<engine>_search_at` entry points; a negative offset ran the
  matcher backwards off the front of the subject buffer. (The v0.9.0 audit's
  input-validation table asserted these checks were present. They were not.)
  `len < 0` is rejected too.
- **LOW — unchecked `alloc()` results.** All 33 lazy-init allocations across
  the five engines are now checked; on failure the engine reports
  `TOO_LARGE` and returns without setting its init flag, so a later call
  retries rather than running on half-initialised state. Previously heap
  exhaustion became a write to the NULL page.

### Fixed

- **`{n,m}` was compiled by re-parsing the atom, corrupting captures.**
  `_<engine>_apply_brace_q` rewound the source cursor and re-ran
  `_parse_primary` per repetition, re-running its non-idempotent side
  effects — one capture index, one name-table slot and one class bitmap
  burned per copy — and re-entering itself, which clobbered the shared
  `_q_splits` scratch. Affected all four regex engines:

  | Pattern | Before | Now |
  |---|---|---|
  | `(?:a{1,2}){1,2}` vs `"aa"` | no match | match |
  | `(a){2}(b)` vs `"aab"` | group 2 = 2nd copy of `a` | group 2 = `b` |
  | `(a){10}` | rejected `SYNTAX` | compiles |
  | `(?<x>a){2}` | rejected `DUPLICATE_NAME` | compiles |

  The re2 case fails **open**: a nested-quantifier deny-rule in a pattern
  gate silently stops matching with `last_error() == 0`. Repetitions are now
  relocated copies of the compiled atom (`_tmpl_save` / `_tmpl_append`); no
  parser state is touched per repetition, which removes the re-entrancy and
  so fixes the `_q_splits` clobber by construction.
- **Split-list capacity contradicted the advertised limit.** All four
  engines reject `n_max > 1000`, but the list held 64 — so `{0,65}`
  through `{0,1000}` were falsely `TOO_LARGE`. Capacity is now
  `<ENGINE>_MAX_QSPLITS = 1000`; `MAX_INSTRS` remains the real backstop.
- **`niyama_fuzzy_search` returned an out-of-range offset.** Under
  `FUZZY_FLAG_UNICODE_NFD` the offset indexed the normalized scratch buffer,
  not the caller's string: a subject of five U+00E9 plus `"dog"` (13 bytes)
  returned **15**. New `_fuzzy_norm_to_orig` translates back by walking the
  original a codepoint at a time; now returns 10, and the result is clamped
  to the subject length regardless.
- **fuzzy silently truncated over-long subjects.** Every `_fuzzy_dp_*` entry
  clamped to `FUZZY_MAX_TEXT_LEN`, so a match past byte 4096 reported "no
  match" with `FUZZY_E_OK` — indistinguishable from a real miss, and
  reachable *inside* the documented limit under NFD because decomposition
  expands the subject. Now reported (see **Added**). `niyama_fuzzy_match`
  additionally rejects the negative error distance, which would otherwise
  have satisfied `d <= max_edits` and returned a **false positive match**.
- **vim `\>` fired at word starts.** `\<` and `\>` both compiled to
  `VIM_OP_BOUNDARY`, the symmetric `\b` test, so each fired at both ends of
  a word; `\>x` matched `"x"` at position 0. `\<foo\>` only looked correct
  because each end is independently a boundary. Now `VIM_OP_WORDBEGIN` (15)
  and `VIM_OP_WORDEND` (16), matching bre's strict semantics since v0.7.0.
- **`\K` inside a lookaround moved the outer match start.** Slot 0 is the
  match start, not a user capture, and positive lookarounds keep their
  sub-captures — so a `\K` inside one rewrote the outer start to a
  zero-width position inside the lookaround, producing an inverted group-0
  span. Slot 0 is now restored on the positive-lookaround success path,
  scoping `\K` as PCRE2 does. Top-level `\K` unchanged.
- Stale in-source documentation corrected: `PCRE_OP_LOOKBEHIND`'s comment
  claimed width and end_pc were bit-packed into arg1 (the emitter and
  matcher put the width in arg2); `src/posix_classes.cyr`'s header still
  described vim as carrying its own copy and called the fold a "v0.9.0
  cleanup" two releases after it happened in v0.8.0;
  `niyama_fuzzy_search`'s comment still described the pre-v0.8.0
  `end - plen` heuristic and cited ADR 0005 as outstanding work.
- `BRE_E_BAD_ANCHOR` is documented as reserved. ADR 0010's freeze table
  marked slot 4 "live" while ADR 0002 called it "reserved — currently
  unused"; the code confirms ADR 0002 (it is never emitted), and the
  declaration now carries the reserved-slot comment pcre's reserved codes
  have.

### Added

- `FUZZY_E_TEXT_TOO_LONG = 4` — subject longer than `FUZZY_MAX_TEXT_LEN`,
  checked after normalization on all four fuzzy entry points. Additive: a new
  value on the existing `niyama_fuzzy_last_error()` accessor, no signature or
  return-value change.
- `PCRE_E_DEPTH_EXCEEDED = 12` — match-time signal that the backtracker hit
  its recursion ceiling, readable via `niyama_pcre_last_error()` after a
  match or search. See **Known limitation**.

### Changed

- **Refactor — duplication consolidated** (per CLAUDE.md § Refactoring
  Policy: three or more instances, measured, same test gates as new code).
  - `_<engine>_at_word_char` was a byte-identical 10-line copy in all four
    engines — the `\w` / `\b` / `\<` / `\>` definition, so a change to the
    character set had to land in four places. Now one
    `_posix_is_word_char` in `src/posix_classes.cyr` with four one-line
    delegates, preserving every call site.
  - The per-thread save-copy loop was hand-inlined **22 times** across the
    three Pike matchers (bre 5, re2 10, vim 7), each repeating the 168-byte
    thread stride and 8-byte header offset. Now `_<engine>_thread_saves_to`.
  - Not done: consolidating the NFA-blob edit primitives
    (`_shift_right` / `_patch_arg1` / `_patch_arg2` / `_shift_targets_one`),
    the class-bitmap helpers, and `_lit_byte`. All are genuine duplication,
    but each is parameterised by engine-specific globals (`_instr_base`,
    `_err`, `_pos`) and sits on the pattern-parsing core. Deferred rather
    than bundled into a release already carrying this many security fixes.
    Note the reviewer's claim that `_lit_byte` is "four byte-identical
    copies" is **not accurate** — the four differ in which engine's error
    constant they set, though all four constants are `= 1`.

### Performance

- **Every one of the 53 benchmark rows is faster or neutral. Zero
  regressions.** Sequential baseline-vs-post-review: mean **−14.29%**,
  median −15.48%, best `fuzzy_medium_pattern_distance` **−33.3%**, worst
  +0.5% (inside its own spread). Confirmed by an interleaved A/B of v1.0.8
  vs v1.0.9 source on the same host (mean −12.81%, median −15.74%).
- These are a **side effect of the leak repairs**, not separate optimization
  work: `_pike_run` was making two *locked* `alloc()` calls per start
  position, so an unanchored N-byte search did 2N locked allocations.
  Removing them is the 5–25% on every `*_search_*` row across the four
  engines. fuzzy's larger 15–27% adds the `_fuzzy_prefold` hoist
  (`_fuzzy_fold` had been recomputed `plen × slen` times for a value
  depending only on the column) and the removal of a per-call 8-byte
  allocation.
- An ASCII fast path was added to `_fuzzy_maybe_normalize`: NFD is provably
  the identity below U+0080, and `str_normalize` allocates ~60× the input
  per call, so an NFD-flagged handle scanning ASCII lines leaked steadily
  for no benefit.
- Full numbers in [`docs/benchmarks.md`](docs/benchmarks.md).

### Measured and rejected

- **Dedup-guarding the per-thread save copy** (16 call sites across
  bre/re2/vim): stage the copy only when `_m_lastgen` shows the target pc is
  not already claimed this generation. Implemented, all 661 assertions
  passed, then measured over 31 rows interleaved — mean −0.29%, median
  −0.12%, every row inside its noise band. The dedup rarely fires at those
  sites, so the guard only adds a branch. **Reverted.**
- The reviewers also flagged "all four engines re-run the matcher from every
  start offset (O(N²))" and "pcre rescans the instruction stream on every
  RECURSE". Both were **refuted** in the verification pass and not acted on.

### Known limitation — pcre recursion depth

`_pcre_match_run` recurses natively for SPLIT and SAVE, so depth scales with
**input position**, not pattern nesting. With `PCRE_MAX_DEPTH = 256`, a
quantifier that must consume more than ~250 positions exhausts it:
`a*$` over 300 `a`s and `(a){200}` over 200 `a`s both report no match
(`(a){100}` over 100 works). Confirmed pre-existing — identical on v1.0.8.

The limit is **not a tunable**: measured against an 8 MB stack,
`_pcre_match_run` frames are ~20 KB and the process SIGSEGVs past ~400
frames, so 256 is already near the ceiling. Raising it trades a false
negative for a crash. The real fix is an explicit heap-allocated backtrack
stack replacing native recursion — a matcher-core rewrite, deferred rather
than carried in this release. Mitigated here by making the condition
observable via `PCRE_E_DEPTH_EXCEEDED`, so a caller can distinguish "no
match" from "gave up".

### Tests / fuzz

- `cyrius test` 6 files / **747 assertions** (was 661; **+86**), 0 failures.
  Every finding above has a regression assertion: brace nesting and capture
  numbering in all four engines, the falsely-rejected `(a){10}` /
  `(?<x>a){2}` / `[a]{0,70}`, negative `from`/`len` on all four
  `search_at`, vim `\<`/`\>` asymmetry, fuzzy over-long rejection and
  NFD offset range, pcre `\K`-in-lookaround and depth observability.
- `cyrius fuzz` 5 harnesses / **1689 assertions**, 0 failures (unchanged).

### Bench

- 53 rows, **0 regressions**, mean −14.29%. See **Performance**.

### ABI summary

- Error codes: `FUZZY_E_TEXT_TOO_LONG = 4` and `PCRE_E_DEPTH_EXCEEDED = 12`
  added (additive; existing accessors). Reserved-but-unused, unchanged:
  `BRE_E_BAD_ANCHOR = 4`, `PCRE_E_LOOKBEHIND_UNSUPPORTED = 2`,
  `PCRE_E_RECURSION_UNSUPPORTED = 4`, `PCRE_E_CONDITIONAL_UNSUPPORTED = 5`.
- Opcodes: `VIM_OP_WORDBEGIN = 15`, `VIM_OP_WORDEND = 16` added. Internal
  encoding — never crosses the public surface.
- The 42 public `niyama_<engine>_*` functions are unchanged in name,
  arity and return semantics. ADR 0010's freeze holds.
- `dist/niyama.cyr` regenerated: 7258 lines (was 6664).


## [1.0.8] — 2026-09-07

Toolchain + vendored-stdlib refresh. No engine source changes; the
`niyama_<engine>_*` surface is untouched (frozen per ADR 0010).

### Changed

- `cyrius` pin bumped 6.5.29 → 6.6.0 — matches the installed toolchain
  wrapper. The 6.5.29 pin had drifted: the wrapper reported
  `manifest-pin: 6.5.29` while `cycc` was already 6.6.0, so every build
  printed `warning: cyrius.cyml pins 6.5.29 but cycc is 6.6.0 —
  toolchain drift`. Note the pin is **advisory for compiler selection** —
  it did not hold builds at 6.5.29; niyama has been compiling under
  6.6.0's `cycc` since the wrapper was installed. The bump is therefore a
  metadata sync that silences the warning, not a compiler change.
- **Vendored `lib/` re-synced from the 6.6.0 snapshot** via
  `cyrius lib sync` (24 files, all byte-identical to
  `~/.cyrius/versions/6.6.0/lib`). 9 files changed content:
  `fmt.cyr`, `io.cyr`, `unicode/casefold.cyr`, `unicode/normalize.cyr`,
  and the five `syscalls_*.cyr` platform leaves. The two `unicode`
  changes are comment/whitespace only — the tables and decode paths
  niyama actually calls are unchanged. Upstream's substantive fixes in
  this range (`fmt_float_buf` carry, `getenv` 8 KB truncation) are in
  modules niyama never calls; `grep` confirms zero `fmt_float` / `getenv`
  references across `src/`, `tests/`, `fuzz/`.
- **Three undeclared files dropped from `lib/`**: `atomic.cyr`,
  `fnptr.cyr`, `result.cyr`. None appear in `[deps].stdlib`, so
  `cyrius lib sync` does not refresh them — they were stale carry-over
  from an older vendor pass, and `result.cyr` in particular was a live
  hazard (see below). They now resolve from the pinned snapshot the same
  way `lib/bench.cyr` always has, so the include graph is unchanged and
  nothing can go stale behind the sync.
- `dist/niyama.cyr` regenerated via `cyrius distlib` at v1.0.8 — 6664
  lines, **byte-identical to v1.0.7 except the version header line**.
- `dist/niyama.deps` — **new file**, auto-generated by `cyrius distlib`
  on 6.6.0 alongside the bundle. A sidecar listing the 9 stdlib leaf
  requirements (`string fmt alloc io vec str syscalls assert unicode`)
  for `cyrius deps` to consume downstream. It belongs with the
  fold-ready artifact, so it is checked in rather than ignored.

### Fixed

- **`tests/niyama.bcyr` did not compile** — the scaffold smoke benchmark
  called `bench("noop", &bench_noop, 1000000)`, but stdlib `lib/bench.cyr`
  exposes no `bench()`; the real API is
  `bench_new()` / `bench_run()` / `bench_report_all()`. It also included
  no stdlib at all, relying on a "Stdlib auto-included via cyrius.cyml"
  comment — but `bench` is not in the declared `[deps].stdlib` set, so it
  could never have resolved. `cycc` refused to emit
  (`1 reachable undefined function(s)`). Rewritten against the real API
  with the same explicit include block the five per-engine harnesses
  carry; it now reports `niyama_noop: ~3ns avg [1000000 iters]`.
  **Pre-existing, not a 6.6.0 regression** — verified to fail identically
  under the 6.5.29 toolchain. It stayed invisible because `cyrius audit`
  was broken from 5.8.65 onward and the documented bench procedure names
  the five per-engine harnesses individually. No engine code involved;
  assertion counts unaffected.

### Security

- **Stale `lib/result.cyr` removed before it could miscompile** (severity
  **LOW**, defence in depth — caught pre-build, never shipped). 6.6.0
  changes `Result` to a `: stack` value form: `Ok(v)` / `Err(e)` return a
  register pair instead of a 16-byte bump allocation, which changes the
  arity of every Result-valued call. `cyrius lib sync` refreshes only the
  declared `[deps].stdlib` subset, and `result.cyr` is not in it — so a
  plain sync would have left 6.6.0's `io.cyr` including a v5.8.28-era
  `result.cyr`, mixing the two ABIs. Avoided by wiping `lib/` before the
  sync rather than syncing over it. **niyama itself has zero exposure** —
  `grep` finds no `Result` / `Ok(` / `Err(` / `is_ok` / `result_unwrap`
  use anywhere in `src/`, `tests/`, `fuzz/`; the risk was confined to the
  vendored tree. Worth recording as a procedure note: **re-vendoring
  `lib/` means wiping it, not syncing over it**, because the sync's scope
  is narrower than the include graph's.

### Tests / fuzz

- No assertion-count change: `cyrius test` 6 files / **661 assertions**,
  `cyrius fuzz` 5 harnesses / **1689 assertions**, both 0 failures —
  identical to the v1.0.7 baseline re-measured immediately before the
  bump. `tests/niyama.bcyr` joins the runnable bench set (6 harnesses,
  was 5).

### Bench

- **No regression.** Naive before/after over the 5 per-engine harnesses
  (53 measurements, 3 runs each, per-row medians) showed 2 rows over the
  ±5% action threshold — `fuzzy_distance_long` (+5.5%) and `fuzzy_match`
  (+6.0%) — against a suspicious **+1.76% mean drift across every row**,
  including `bre`, which touches none of the changed stdlib modules. That
  uniform positive bias is the signature of host drift over the session,
  not of a code change, so the comparison was redone as a **controlled
  interleaved A/B**: same `cycc` (6.6.0), same sources, only `lib/`
  differing, alternating old/new runs 5× each to cancel time-ordered
  drift. Result over the 3 affected engines (`fuzzy`, `pcre`, `re2`, 29
  rows): **0 rows exceed ±5%**, drift mean **−0.12%**, median **−0.23%**,
  largest single drift **+2.5%** (`fuzzy_case_insensitive`, inside its own
  7.2% run-to-run spread). The two flagged fuzzy rows land at −0.8% and
  +0.1% under the control. Confirmed directly: the old-lib tree
  re-measured after the fact gives `fuzzy_match: 462ns` against the
  new-lib 461ns — the "before" 435ns was simply an earlier, faster host
  state.

### Toolchain notes

- **DCE binary: 323,416 B → 323,432 B (+16 B, +0.005%).**
- **Correction to the v1.0.7 entry**, which recorded "the DCE'd smoke
  binary grew 4,544 B → 401,240 B". 401,240 B is the **non-DCE** size on
  6.5.29; that toolchain's DCE build is 323,416 B. Both were re-measured
  here against the 6.5.29 toolchain to attribute the bump honestly. The
  substance of the v1.0.7 note is unaffected — the ~88× growth was still
  `[deps] stdlib` auto-include starting to link at 6.5.16, per ADR 0008's
  `lib/unicode/*_data.cyr` tables.
- **`cyrius audit` works again on 6.6.0.** It was known-broken from
  5.8.65 (missing `~/.cyrius/bin/check.sh`); that file is still absent,
  but 6.6.0's audit no longer depends on it. Two findings, both handled
  above or accepted: the `tests/niyama.bcyr` compile failure (fixed), and
  a `fmt` disagreement on `tests/{bre,re2,pcre,vim}.tcyr`. The `fmt`
  finding is **cosmetic and deliberately not actioned** — `cyrius fmt`
  wants continuation lines flattened to a 6-space indent, replacing the
  align-under-open-paren style used consistently across these files. Same
  accepted-cosmetic-noise category as the 11 long-line `cyrius lint`
  warnings, which are unchanged at 11.
- **`cyrius build` / `cyrius deps` rewrite `cyrius.cyml`'s `description`
  field**, truncating it at the first `;` — the trailing
  "; foldable into stdlib per sandhi pattern" was silently dropped and had
  to be restored. Watch for this on the next bump; it is a toolchain
  manifest-normalisation bug, not an intentional edit.


## [1.0.7] — 2026-08-19

### Changed

- `cyrius` pin bumped 6.4.64 → 6.5.29 — matches installed toolchain wrapper
  (6.4.64 pin had drifted; wrapper printed `manifest-pin: 6.4.64 (drift — wrapper
  is 6.5.29)` on every invocation). No engine source changes — niyama's `[deps]`
  carries no carved-out modules. Verified green on 6.5.29: `cyrius deps --no-lock`
  resolves cleanly (21 stdlib files + 7 under `lib/unicode/`), clean DCE build OK,
  `.tcyr` suite 6 files / 661 assertions, `cyrius fuzz` 5 harnesses / 1689
  assertions, all 5 per-engine bench harnesses (`bre`, `re2`, `pcre`, `fuzzy`,
  `vim`) run clean — 0 failures throughout.
- `dist/niyama.cyr` regenerated via `cyrius distlib` at v1.0.7 (6664 lines,
  byte-identical to v1.0.6 except the version header — pin-only release).

### Fixed

- **`src/main.cyr` smoke banner wrote 2 bytes past the end of its string
  literal.** The `syscall(1, 1, "...", 87)` write length was 87 while the literal
  is 85 bytes, so every run emitted two bytes of adjacent `.rodata` to stdout
  (visible as a trailing `00 00` in `./build/niyama | hexdump -C`). Corrected to
  85. Severity **LOW** (defense in depth): the over-read is a fixed 2-byte
  constant into the program's own read-only segment, is not attacker-influenced
  (niyama's smoke entry takes no input), and cannot reach past the mapped page.
  Pre-existing since v1.0.0; found by the v1.0.7 buffer-safety re-scan per
  CLAUDE.md § Security Hardening step 2. Engine code is unaffected — the defect
  was confined to the smoke entry, which is not part of the frozen
  `niyama_<engine>_*` surface and not included in `dist/niyama.cyr`.
- Smoke banner version string was pinned at `niyama 1.0.0` since the v1.0.0
  freeze; it now reports the real `VERSION` (`niyama 1.0.7`). The replacement is
  length-neutral, so the corrected 85-byte write stays exact.

### Tests / fuzz

- No assertion-count change: `cyrius test` 6 files / **661 assertions**,
  `cyrius fuzz` 5 harnesses / **1689 assertions**, both 0 failures — identical
  to the v1.0.6 baseline re-measured on 6.4.64 immediately before the bump.

### Bench

- **No regression.** All **57** measurements across the 5 harnesses compared
  old-pin (6.4.64) vs new-pin (6.5.29) on the same host, same tree, same
  vendored `lib/`. Single-run sampling showed 14 rows apparently over the ±5%
  action threshold, so each pin was re-run **3×** and compared on per-row
  medians: **0 rows** exceed ±5% once each row's own run-to-run spread is
  accounted for. Aggregate drift mean **+0.04%**, median **+0.20%**. The one
  row still nominally over threshold, `bre_search_class` (+7.0%), has an
  old-side spread of 8.3% — noise, not signal. Both pins report the same
  measured timer floor (~1.34µs/clock-read, subtracted per sample), so the
  comparison is methodologically like-for-like.

### Toolchain notes — binary size grew because `[deps]` finally links

- **The DCE'd smoke binary grew 4,544 B → 401,240 B (~88×) across the bump.**
  The cause is *not* lost dead-code elimination — it is that cyrius **≤ 6.5.15
  silently ignored `[deps] stdlib` auto-include**, and **6.5.16 fixed it**. The
  old binary was small because the declared stdlib was never linked at all.

  Measured with a probe calling `unicode_category(48)` / `unicode_category(65)`
  with **no explicit `include`**, relying solely on `cyrius.cyml [deps]`:

  | toolchain | result |
  |---|---|
  | 6.4.64, 6.5.10, 6.5.14, 6.5.15 | `warning: undefined function 'unicode_category'` ×3, no working binary |
  | 6.5.16, 6.5.17, 6.5.20, 6.5.29 | builds, returns the correct categories (exit 80), 0 warnings |

  Note the old failure mode was a **warning, not an error** — a manifest-only
  build could emit a binary containing an undefined call.

  So the new size is the manifest's 9 declared stdlib modules being linked as
  declared, ~307 KB of which is the `lib/unicode/*_data.cyr` tables. With an
  explicit `include "lib/unicode/categories.cyr"` — the spelling niyama actually
  uses — 6.4.64 links fine and produces 66,920 B, confirming the module itself
  was always reachable when named directly.

- **niyama was never functionally affected**, which is why this went unnoticed
  through v1.0.6. Every `tests/*.tcyr` and every engine consumer uses explicit
  `include` lines (`lib/unicode/categories.cyr`, `casefold.cyr`, `normalize.cyr`,
  …), and `src/main.cyr` references no stdlib at all — it only uses the `syscall`
  builtin. Nothing ever depended on the broken auto-include path.

- **Residual observation** (not acted on): 6.5.16+ links every module the
  manifest declares whether or not the entry point references it, so the smoke
  binary carries the full unicode tables it never calls. That is defensible
  link-as-declared behaviour rather than a defect, and `[deps]` is shared with
  the library surface, so it stays as-is. Recorded because binary size is a
  tracked release metric per CLAUDE.md § CI/Release.

  Scope note: this affects the **smoke binary only**. niyama ships as a library;
  its consumer-facing artifact is the `dist/niyama.cyr` source bundle, whose size
  is unchanged.

## [1.0.6] — 2026-07-16

### Changed

- `cyrius` pin bumped 6.2.1 → 6.4.64 — matches installed toolchain wrapper
  (6.2.1 pin had drifted; wrapper printed `manifest-pin: 6.2.1 (drift — wrapper
  is 6.4.64)` on every invocation). Zero source changes — niyama's `[deps]`
  carries no carved-out modules. Verified green on 6.4.64: `cyrius deps` resolves
  cleanly, DCE build OK, `.tcyr` suite 6 files / 661 assertions, `cyrius fuzz`
  5 files / 1689 assertions, all 5 per-engine bench harnesses (`bre`, `re2`,
  `pcre`, `fuzzy`, `vim`) run clean, all 0 failures.
- `dist/niyama.cyr` regenerated via `cyrius distlib` at v1.0.6 (6664 lines,
  byte-identical to v1.0.5 except the version header — pin-only release).

## [1.0.5] — 2026-06-12

### Changed

- `cyrius` pin bumped 6.1.27 → 6.2.1 (ecosystem-wide stdlib pin sweep onto the
  current toolchain). No source changes — niyama's `[deps]` carries no carved-out
  modules. Verified green on 6.2.1: `cyrius deps` resolves cleanly, `.tcyr` suite
  109/109, bench 6/6, `dist/niyama.cyr` regenerated via `cyrius distlib`.

## [1.0.4] — 2026-06-10

### Changed

- `cyrius` pin bumped 6.0.1 → 6.1.27 — matches installed
  toolchain wrapper (6.0.1 pin had drifted; wrapper printed
  `manifest-pin: 6.0.1 (drift — wrapper is 6.1.27)` on every
  invocation). Zero source changes; build/test/fuzz green
  byte-for-byte against 6.0.1 baseline (109 tests + 6 build
  tests, 5 fuzz suites, 0 failures).
- `dist/niyama.cyr` regenerated via `cyrius distlib` at v1.0.4
  (6664 lines, unchanged from v1.0.3 — pin-only release).

## [1.0.3] — 2026-05-21

### Changed

- `cyrius` pin bumped 5.11.4 → 6.0.1 — matches installed
  toolchain wrapper (5.11.4 pin had drifted; wrapper printed
  `manifest-pin: 5.11.4 (drift — wrapper is 6.0.1)` on every
  invocation). Zero source changes; build/test/fuzz green
  byte-for-byte against 5.11.4 baseline (109 tests, 5 fuzz
  suites, 0 failures).
- `dist/niyama.cyr` regenerated via `cyrius distlib` at v1.0.3
  (6664 lines, unchanged from v1.0.2 — pin-only release).

### Fixed

- **Release upload of `cyrius.lock` no longer fails.** Cyrius
  6.0.1's `cyrius deps` truncates `cyrius.lock` to 0 bytes when
  there are no external deps to lock (niyama is stdlib-only per
  CLAUDE.md "Rules"), and GitHub's release-asset API rejects
  0-byte assets with `size must be greater than or equal to 1`.
  Workaround mirrors the yukti / patra pattern: commit a stub
  `cyrius.lock`, run `cyrius deps --no-lock` in CI / release so
  the toolchain doesn't overwrite it. Drop `--no-lock` once the
  upstream lockfile writer is fixed.

### Added

- `cyrius.lock` (comment-only stub) is now shipped as a release
  asset alongside the source tarball, dist bundle, and smoke
  binaries; checksum included in `SHA256SUMS`.

## [1.0.2] — 2026-05-11

### Changed

- **Stdlib annotation pass**: every public fn in `src/*.cyr`
  carries a `: i64` return-type annotation. Mechanical pass
  matching cyrius's v5.11.x annotation arc; parse-only, zero
  runtime / codegen change.
- `cyrius` pin bumped 5.8.65 → 5.11.4 — required for `: i64`
  return-type syntax (v5.10.x REAL TYPE SYSTEM).
- `dist/niyama.cyr` regenerated via `cyrius distlib` at v1.0.2
  (6664 lines). Ready for next cyrius-side fold-in slot.

## [1.0.1] — 2026-05-06

**Fold-trigger release + bundled-dist correction.**

The v1.0.0 ship had a defect: `dist/niyama.cyr` was the
108-line `include`-manifest scaffold (header said "Do not edit
-- rebuild with: scripts/build-dist.sh (post-M1)" but the
build-dist.sh never landed). Vendoring that file as
`lib/niyama.cyr` would dangle on `include "src/posix_classes.cyr"`
from the consumer's lib/ path. v1.0.1 fixes the dist via
`cyrius distlib` — the canonical Cyrius bundling tool — yielding
a proper inlined 6,664-line single-file artifact.

### Fixed

- **Bundled dist** (`dist/niyama.cyr`): regenerated via
  `cyrius distlib` against new `[lib] modules = [...]` block
  in `cyrius.cyml`. Inlines all 7 modules (posix_classes,
  unicode_props, bre, re2, pcre, fuzzy, vim) into a single
  artifact ready for byte-identical fold-in. v1.0.0's manifest
  variant retired; sandhi/sakshi/patra/sigil precedent now
  honored.

### Planning

- **ADR 0011 — Triggered.** Fold trigger fires at cyrius v5.9.0
  ship. AGNOS-lineage consumer gate met by:
  1. cyim (consumer #1, active).
  2. AGNOS bare-metal kernel (consumer #2, queued for
     cyrius v5.10.0; long-horizon-confirmed pin).
  Cyrius v5.9.0 vendors `lib/niyama.cyr` byte-identical from
  this release. niyama-the-repo enters fold-maintenance mode:
  v1.x patches still land here, propagate via cyrius update;
  post-fold extensions land in cyrius stdlib's vendored copy.

## [1.0.0] — 2026-05-05

**Fold-ready release.** Public surface locked per ADR 0010.
v1.0 ships fold-ready but does not fold at this release per
ADR 0011 — cyrius stdlib vendors `dist/niyama.cyr` as
`lib/niyama.cyr` byte-identical when a second long-horizon
consumer materializes (cyim is #1). niyama-the-repo enters
maintenance mode; v1.x patches are bug-fix only.

This release sweeps the v0.9.0 review remainders (LOW-severity
items) and rounds out documentation completeness per the
agnosticos `example_claude.md` template.

### Planning

- **ADR 0011 — Accepted.** Fold readiness + post-v1.0 fold
  trigger. v1.0 is fold-ready (frozen surface ✓, audit clean ✓,
  comprehensive tests + fuzz + bench history ✓), but actual fold
  awaits the second long-horizon AGNOS-lineage consumer per ADR
  0001's gate. Trigger checklist documented for the future
  consumer-#2 moment.
- **CLAUDE.md completeness.** Added the 5 sections deferred from
  v0.9.0 P(-1) step 8: Cyrius Conventions, CI / Release,
  Documentation Structure, .gitignore (Required), CHANGELOG
  Format. niyama CLAUDE.md now matches the agnosticos
  `example_claude.md` template.
- **`docs/api/README.md`** — first consolidated public API
  reference. Mirrors ADR 0010's freeze contract in
  human-readable form per engine. Useful for consumers vendoring
  `dist/niyama.cyr`.

### Added

- **`tests/re2.tcyr` + `tests/pcre.tcyr`** — `(?i)ß`
  semantics-lock tests (C2). Locks the v0.8.0 1:1-fold-only
  behavior so a future implementer cannot silently swap to
  `unicode_fold` (full-fold) without an ADR.
- **`tests/pcre.tcyr`** — recursion + lookaround nesting tests
  (C4). Exercises `_pcre_recurse_stop_pc` save/restore at
  LOOKAHEAD / LOOKBEHIND / ATOMIC entry. 4 nested-pattern
  cases.
- **`tests/{bre,re2,pcre,fuzzy,vim}.tcyr`** — empty-pattern
  semantics-lock tests (C5). All 5 engines: empty pattern
  compiles, matches empty input, matches at start of any input
  (fuzzy: distance grows linearly with input length).

### Changed

- `.gitignore` — added release-artifact ignores (`cyrius-*.tar.gz`,
  `*.tar.gz`, `SHA256SUMS`) per CLAUDE.md § .gitignore section.
  niyama-specific note: `dist/` and `lib/` remain checked in
  (vendored stdlib + fold-ready artifact).
- `state.md` — engine-selection rubric extended with v1.0 known
  asymmetries section: fuzzy `_search_at` gap (A1), long
  property name limitations (G3), absolute anchor `\A`/`\z`/`\Z`
  porting note (G4), `(?i)` 1:1-fold-only semantics, and
  `compile_opts` asymmetry across engines.

### Removed

- `docs/development/v0.9.0-review-findings.md` — working doc
  for the v0.9.0 P(-1) review pass; lifecycle-bound, deleted
  at v1.0 ship per its own header note. Findings consolidated
  into the v0.9.0 + v1.0 CHANGELOG sections, the security
  audit, and the architecture notes.

### Tests / fuzz

- `tests/bre.tcyr` — **112** (was 109; +3 empty-pattern).
- `tests/re2.tcyr` — **175** (was 169; +3 ß semantics-lock,
  +3 empty-pattern).
- `tests/pcre.tcyr` — **206** (was 188; +3 ß, +12 recursion
  nesting, +3 empty-pattern).
- `tests/fuzzy.tcyr` — **57** (was 53; +4 empty-pattern).
- `tests/vim.tcyr` — **109** (was 106; +3 empty-pattern).
- `tests/niyama.tcyr` — 2 (unchanged).
- Aggregate: **6 files, 661 assertions, all passing** (was 627;
  +34).
- Fuzz: 1689 assertions, unchanged from v0.9.0 (no engine code
  changes in v1.0).

### Bench

No engine code changes in v1.0; bench numbers carry forward from
v0.9.0 unchanged. See `docs/benchmarks.md`.

### v1.0 surface (frozen — see ADR 0010)

- **5 public engines** (bre, re2, pcre, fuzzy, vim) with their
  per-engine ABIs locked.
- **39 public function symbols** across the engines (per
  `docs/api/README.md`).
- **34 distinct error code values** across the 5 engines, plus
  4 reserved-but-unused slots (3 in pcre, 0 in others) for ABI
  stability.
- **All `MAX_*` capacity limits frozen** (`MAX_INSTRS = 4096`,
  `MAX_CLASSES = 64`, `MAX_SAVES = 20`, `MAX_NAMES = 9`, fuzzy
  `MAX_PAT_LEN = 256`, `MAX_TEXT_LEN = 4096`).
- **Semantic invariants frozen**: re2/bre/vim no-backref through
  v1.0 (vim post-fold revisit pinned per ADR 0009); pcre as the
  only backtracking engine with step + depth bounds; Pike NFA
  linear-time guarantee for accepted patterns.

### Post-v1.0

niyama-the-repo enters maintenance mode. Bug-fix patch releases
(v1.0.x) only — no surface changes. Post-fold extensions per ADR
0010's evolution model land in cyrius stdlib's vendored
`lib/niyama.cyr` once the fold trigger fires (ADR 0011).

Pinned post-fold extension candidates:
- vim backref `\1`-`\9` (ADR 0009, decision-gated on cyim ask).
- fuzzy `niyama_fuzzy_search_at` (A1 review finding).
- Long Unicode property names + Unicode scripts (G3).
- `(?i)` full case folding via `unicode_fold` (C2 lock allows
  the upgrade post-fold with a new ADR).

## [0.9.0] — 2026-05-05

M5 P(-1) hardening + surface freeze release. Last release before
v1.0 fold-ready. Per ADR 0010, the public `niyama_<engine>_*` API
surface is locked through v1.0; post-fold extensions land via
cyrius stdlib once the fold gate is met.

The 9-step P(-1) pass per
[CLAUDE.md § Process](CLAUDE.md#p1-scaffold--project-hardening-before-any-new-features)
ran clean: cleanliness baseline → bench baseline → deep review →
PCRE2 CVE cross-check → security audit → fixes → post-review
benchmarks → freeze ADR → closeout. **No CRITICAL/HIGH findings.**

### Planning

- **ADR 0009 — Accepted.** bre/vim backref review concluded as
  asymmetric split: bre permanently out (v1.0 + post-fold), vim
  out for v1.0 with explicit post-fold revisit via cyrius stdlib
  `lib/niyama.cyr` if the fold gate is met. re2 structurally
  backref-free, permanent. Containment design captured for the
  post-fold vim extension. ADR 0002 + ADR 0006 footnotes updated.
- **ADR 0010 — Accepted.** Surface freeze. Locks public API,
  error-code numbering, opcode IDs, capacity limits, and semantic
  invariants for v1.0. Post-freeze evolution model documented:
  v1.x patch-only, post-fold via cyrius stdlib for additive
  extensions, v2.0 hypothetical for non-additive changes.
- **`docs/audit/2026-05-05-audit.md`** — first formal niyama
  security audit. 8-item checklist walked per first-party-standards;
  no CRITICAL/HIGH findings. Two MEDIUM items (boundary test
  coverage C1, invalid-UTF-8 input fuzz coverage C3) addressed
  in this release.
- **`docs/development/v0.9.0-review-findings.md`** — internal
  deep-review working doc. Findings split into v0.9.0 primaries
  vs v1.0 remainders per user direction. Deleted at v1.0.
- **`docs/benchmarks.md`** — first comprehensive bench history.
  v0.8.0 baseline + v0.9.0 step-7 diff (no regressions, all
  rows within ±2.5% noise).
- **`docs/architecture/`** — first 4 architecture notes:
  position-stepping asymmetry, save-table layout, class-bitmap
  scope, no-shared-matcher-kernel.

### Added

- **`niyama_re2`** — POSIX bracket classes `[[:alpha:]]`,
  `[[:digit:]]`, `[[:alnum:]]`, `[[:space:]]`, `[[:upper:]]`,
  `[[:lower:]]`, `[[:xdigit:]]`, `[[:punct:]]`, `[[:print:]]`,
  `[[:graph:]]`, `[[:cntrl:]]`, `[[:blank:]]`. **Fixes ADR 0007
  oversight** — bre/pcre/vim got POSIX classes in v0.7.0 / v0.8.0;
  re2 was missed. v0.9.0 closes the gap by hooking
  `_re2_parse_class` into the shared `src/posix_classes.cyr`
  module. ~10 lines of new parser code; no new opcode
  (re-uses existing `RE2_OP_CLASS`).
- **Boundary tests per regex engine** — bre / re2 / pcre / vim
  test groups verifying `MAX_*` limits error cleanly. Locks the
  freeze contract.
- **Invalid-UTF-8 input fuzz seeds** — re2 / pcre / vim fuzz
  harnesses gain explicit malformed-UTF-8 input cases (lone
  continuation byte, truncated 2/3/4-byte sequences, invalid
  leading byte, lone surrogate, mixed valid+invalid). Validates
  the codepoint-stepping outer loop's `_uc_decode_utf8` fallback
  handles invalid bytes without crashing or looping.

### Tests / fuzz

- `tests/bre.tcyr` — **109** (was 107; +2 boundary).
- `tests/re2.tcyr` — **169** (was 147; +18 POSIX classes,
  +4 boundary).
- `tests/pcre.tcyr` — **188** (was 185; +3 boundary).
- `tests/fuzzy.tcyr` — **53** (unchanged).
- `tests/vim.tcyr` — **106** (was 104; +2 boundary).
- `tests/niyama.tcyr` — **2** (unchanged).
- Aggregate: **6 files, 627 assertions, all passing** (was 598,
  +29).
- Fuzz: `bre 215` / `fuzzy 757` / `re2 241` (+11) / `pcre 250`
  (+11) / `vim 226` (+7). Aggregate: **5 files, 1689 assertions,
  all passing** (was 1660, +29).

### Bench (regression check)

All 47 measurements within **±2.5%** of v0.8.0 baseline. No
regressions. Detail in `docs/benchmarks.md`.

The B4 review finding (pcre in-loop saves alloc) showed no
measurable impact at the v0.8.0 bench corpus; deferred to
post-fold per the gating decision.

### Frozen at v1.0 surface (per ADR 0010)

- All `niyama_<engine>_*` public APIs.
- All `<ENGINE>_E_*` error code numeric values (incl.
  reserved-but-unused slots: `PCRE_E_LOOKBEHIND_UNSUPPORTED`,
  `PCRE_E_RECURSION_UNSUPPORTED`, `PCRE_E_CONDITIONAL_UNSUPPORTED`).
- All capacity limits (`MAX_INSTRS = 4096`, `MAX_CLASSES = 64`,
  `MAX_SAVES = 20`, `MAX_NAMES = 9`, `FUZZY_MAX_PAT_LEN = 256`,
  etc.).
- Semantic invariants: re2/bre/vim no-backref, pcre as the only
  backtracking engine, Pike NFA linear-time guarantees, fuzzy
  byte-Levenshtein.
- Opcode IDs per engine (internal but encoded in `dist/niyama.cyr`
  artifact).

### Deferred to v1.0

Per the v0.9.0 review's primaries-vs-remainders split:

- **A1** — fuzzy `_search_at` ABI gap (post-fold candidate per
  ADR 0010).
- **C2** — `(?i)ß` ASCII-only-fold semantics-lock test.
- **C4** — recursion + lookaround nesting tests (correctness
  verified by inspection in audit; tests come at v1.0).
- **C5** — empty-pattern tests across engines.
- **F2** — public API listing → `docs/api/`.
- **CLAUDE.md** completeness — Cyrius Conventions, CI/Release,
  Documentation Structure, `.gitignore`, CHANGELOG Format
  sections from agnosticos `example_claude.md` template.
- **Fold ADR** itself (template: sandhi ADR 0002).

## [0.8.0] — 2026-05-05

M4.5 completion release. Per ADR 0008's Unicode-stdlib pivot, every
remaining M4.5 deferral ships in one bundle (collapsed from a
four-sub-release plan at user direction — don't fragment a coherent
milestone). Cyrius 5.8.65's `lib/unicode/` carries the UCD tables
niyama would have built; `src/unicode_props.cyr` is the small new
parser module that wires `\p{NAME}` syntax onto the stdlib lookups.

### Changed

- **Toolchain pin** bumped from `5.8.42` → `5.8.65` in `cyrius.cyml`.
  Required floor: stdlib `lib/unicode/` arrived at .49/.50/.51, codec
  lift at .55, NFKC/NFKD at .60. ADR 0008 records the dependency.
- **`[deps].stdlib`** adds `unicode` — vendors
  `lib/unicode/{categories,casefold,normalize,_decode,_*data}.cyr`
  into `lib/` via `cyrius update`.
- **niyama_re2 / niyama_vim**: matcher loop is now codepoint-stepped
  (was byte-stepped). For ASCII inputs this is a no-op; for multi-byte
  UTF-8, `.`/`\d`/`\w`/`\s`/`[abc]` advance by full codepoint length
  rather than splitting a multi-byte sequence. niyama_pcre stays
  byte-stepped; UPROP and UCHAR_CI handle their own multi-byte
  decode internally.
- **niyama_re2 / niyama_vim**: literal multi-byte chars in patterns
  now compile to a single UCHAR opcode (one cp per opcode) instead
  of byte-by-byte CHAR sequences. Fixes a regression that
  codepoint-stepping would have introduced — pattern `α` no longer
  splits across two CHAR(0xCE)/CHAR(0xB1) opcodes.

### Added

- **`src/unicode_props.cyr`** — shared `\p{NAME}` / `\P{NAME}` parser
  helper. Recognizes 7 single-letter aggregate categories
  (`L M N P S Z C`) and 30 two-letter leaf categories
  (`Lu Ll Lt Lm Lo Mn Mc Me Nd Nl No Pc Pd Ps Pe Pi Pf Po Sm Sc Sk
  So Zs Zl Zp Cc Cf Cs Co Cn`). Returns a 30-bit GeneralCategory
  bitmask; matchers test via stdlib `unicode_category(cp)`. Long
  property names (`\p{Letter}`, `\p{Greek}`, etc.) and Script /
  Block properties are out of scope; pinned v0.8.x if a consumer
  asks.
- **niyama_re2** (clears 1 of 1 ADR 0003 deferral):
  - Unicode property classes `\p{L}` / `\P{L}` etc. via two new
    opcodes `RE2_OP_UPROP` (= 16), `RE2_OP_NUPROP` (= 17). Mask
    packed into upper 32 bits of word0.
  - Multi-byte literal pattern char support — `RE2_OP_UCHAR` (= 18)
    stores a codepoint; emitted whenever the parser sees a non-ASCII
    literal. Codepoint-stepped matcher advances by UTF-8 length.
  - `(?i)` Unicode case-fold upgrade — under `(?i)`, multi-byte
    literals emit `RE2_OP_UCHAR_CI` (= 19) which stores
    `unicode_to_lower(cp)`; matcher folds input cp the same way and
    compares. ASCII path unchanged (still uses `RE2_OP_CHAR_CI`).
    1:1 case mappings only; full case folding (`ß`↔`SS` etc.) is
    not in scope for v0.8.0.
  - New error code `RE2_E_BAD_PROPERTY = 8` for unrecognized
    `\p{NAME}`. Frozen-at-M2 codes 0..7 unchanged.
- **niyama_pcre** (clears 2 of 3 ADR 0004 deferrals):
  - Unicode property classes — `PCRE_OP_UPROP` (= 24),
    `PCRE_OP_NUPROP` (= 25). Top-level `\p{L}` works; inside a
    char class (`[\p{L}]`) still rejected — char classes are byte
    bitmaps, folding cp-properties in is out of scope.
  - `(?i)` Unicode case-fold upgrade — `PCRE_OP_UCHAR_CI` (= 26)
    for multi-byte literals under `(?i)`, mirroring re2.
  - Lookbehind `(?<=...)` `(?<!...)` — `PCRE_OP_LOOKBEHIND` (= 28),
    `PCRE_OP_NLOOKBEHIND` (= 29). Fixed-width compile-time analysis
    via new `_pcre_compute_width` helper. Variable-width bodies
    (alternation with mismatched arm widths, quantifiers, `\p{L}`,
    backref) reject with new error `PCRE_E_LOOKBEHIND_VARWIDTH`
    (= 10). PCRE2 10.43 model.
  - Recursion `(?R)` (whole pattern) and `(?P>NAME)` (named group)
    — `PCRE_OP_RECURSE` (= 30) plus a `_pcre_recurse_stop_pc`
    matcher global for stop-at-close-save semantics. Numeric
    `(?N)` syntax not in v0.8.0; pin v0.8.x if a consumer asks.
    Saves snapshot/restored across the recursive call so inner
    captures don't leak (PCRE2-compatible).
  - New error codes:
    - `PCRE_E_BAD_PROPERTY = 9` (unrecognized `\p{NAME}`)
    - `PCRE_E_LOOKBEHIND_VARWIDTH = 10` (variable-width body in
      `(?<=...)` / `(?<!...)`)
    - `PCRE_E_BAD_RECURSION_REF = 11` (`(?P>NAME)` referencing
      undefined group)
  - Frozen-but-narrowed slots: `PCRE_E_LOOKBEHIND_UNSUPPORTED` (= 2)
    no longer emitted at top level; `PCRE_E_UNICODE_PROP_UNSUPPORTED`
    (= 3) now narrows to "inside `[...]` only";
    `PCRE_E_RECURSION_UNSUPPORTED` (= 4) reserved-but-unused. ABI
    stability per ADR 0007's reserved-slot precedent.
- **niyama_fuzzy**:
  - `FUZZY_FLAG_UNICODE_NFD` (= 2) — pattern + input both pass
    through stdlib `str_normalize(s, NFD)` before the Levenshtein
    DP. `café` (NFC) and `café` (NFD) become equivalence-classed
    at distance 0.
  - Exact start-position recovery in `niyama_fuzzy_search` — new
    `_fuzzy_recover_start` reverse-DP pass replaces the
    `end_pos - plen` heuristic. Same O(plen × end_pos) complexity
    as the forward pass.
  - New error code `FUZZY_E_NFD_OVERFLOW = 3` for patterns whose
    NFD form exceeds `FUZZY_MAX_PAT_LEN`.
- **niyama_vim**:
  - Unicode property classes `\p{L}` etc. — `VIM_OP_UPROP` (= 12),
    `VIM_OP_NUPROP` (= 13). Codepoint-stepped matcher matches re2.
  - Multi-byte literal pattern char support — `VIM_OP_UCHAR` (= 14).
  - New error code `VIM_E_BAD_PROPERTY = 5`.
- **vim → src/posix_classes.cyr refactor** — `_vim_match_posix_class`
  and `_vim_class_apply_posix` now delegate to the shared module,
  deleting ~85 lines of duplicate POSIX-class fillers + name
  recognizer. Pre-v0.8.0 vim carried its own copy as deliberate
  duplication (per ADR 0007's risk-bounded v0.7.0 carve); the fold
  was the v0.9.0-was cleanup, pulled forward into v0.8.0 since
  ADR 0008 collapsed the M4.5 sub-releases.

### Deferred

- **bre / vim backref `\1`-`\9`** — surfaced at v0.8.0 ship per the
  M1 / M4 "potentially post-v1.0; document, don't skip" call. User
  direction: **v0.8.1 slot collapses (no release); review pin moves
  to v0.9.0 with broader scope** — not just "implement yes/no" but
  the exposure surface (ABI shape, kernel vs. per-engine policy,
  error-code reuse, re2 guarantee preservation, consumer impact).
  v0.9.0 deliverable is the review itself; whether code lands
  depends on what it concludes.

### Tests / fuzz

- `tests/bre.tcyr` — 107 (unchanged).
- `tests/re2.tcyr` — **147** (was 101): +37 unicode-prop, +5 (?i)
  Unicode, +4 multi-byte literals.
- `tests/pcre.tcyr` — **185** (was 140): +21 unicode-prop, +5 (?i)
  Unicode, +12 lookbehind, +12 recursion (with the 4 deferred-rejection
  tests removed since features now land).
- `tests/fuzzy.tcyr` — **53** (was 45): +4 NFD, +4 exact-start.
- `tests/vim.tcyr` — **104** (was 88): +13 unicode-prop, +3 multi-byte.
- Aggregate: **6 files, 598 assertions, all passing** (was 483, +115).
- Fuzz: **1660 assertions** (was 1658, +2 from refined pcre rejection
  invariants).

### ABI summary (frozen-at-M3 numbers preserved per ADR rules)

- New opcodes by engine: re2 +4 (UPROP, NUPROP, UCHAR, UCHAR_CI),
  pcre +6 (UPROP, NUPROP, UCHAR_CI, LOOKBEHIND, NLOOKBEHIND, RECURSE),
  vim +3 (UPROP, NUPROP, UCHAR).
- New error codes: re2 +1 (BAD_PROPERTY = 8), pcre +3 (BAD_PROPERTY
  = 9, LOOKBEHIND_VARWIDTH = 10, BAD_RECURSION_REF = 11), fuzzy +1
  (NFD_OVERFLOW = 3), vim +1 (BAD_PROPERTY = 5).
- Reserved (not emitted but slot kept): pcre slot 2
  (LOOKBEHIND_UNSUPPORTED), pcre slot 4 (RECURSION_UNSUPPORTED).

## [0.7.0] — 2026-05-03

M4.5 first-of-three catch-up release: the no-Unicode-dep slice. Per
ADR 0007, eight features land across bre/re2/pcre, all sharing one
small new module `src/posix_classes.cyr`. Lookbehind + pcre
recursion remain deferred to v0.8.0; Unicode work to v0.9.0.

### Added

- **`src/posix_classes.cyr`** — shared ASCII fillers + name
  recognizer for the 12 POSIX bracket classes (`alpha`, `digit`,
  `space`, `upper`, `lower`, `alnum`, `blank`, `cntrl`, `graph`,
  `print`, `punct`, `xdigit`). Used by bre + pcre. (vim still
  carries an in-engine copy from M4 — folding is a v0.9.0
  cleanup.)
- **niyama_bre**:
  - GNU `\<` / `\>` word boundaries with **strict** semantics —
    distinct from `\b`. Two new opcodes `BRE_OP_WORDBEGIN` (= 10)
    and `BRE_OP_WORDEND` (= 11). Matches `grep -G` traditional
    behavior.
  - POSIX bracket classes `[[:alpha:]]` etc. via the shared
    module. Unknown class names → `BRE_E_SYNTAX`.
- **niyama_re2**:
  - Named captures `(?<NAME>...)` and `(?P<NAME>...)` with
    `niyama_re2_group_by_name(nfa, name)` lookup. Mirrors the
    pcre name-table mechanism (40-byte slots, 9-name max).
  - Inline flags `(?i)`, `(?m)`, `(?s)` and combinations
    (e.g. `(?ims)`). Pattern-wide effect from declaration onward.
  - Four new opcodes — `RE2_OP_CHAR_CI` (= 12), `RE2_OP_BOS`
    (= 13), `RE2_OP_EOS` (= 14), `RE2_OP_ANY_NONL` (= 15).
  - New error code `RE2_E_DUPLICATE_NAME = 7` (next-available;
    M2-frozen codes 0..6 unchanged).
- **niyama_pcre**:
  - POSIX bracket classes via the shared module.
  - Inline flags `(?i)`, `(?m)`, `(?s)` + combinations.
  - `\K` reset-match-start — emits `SAVE 0`, overrides implicit
    match-start save (same mechanism as vim's `\zs`).
  - Branch-reset groups `(?|...)` — alternatives reuse capture
    numbers.
  - Conditional patterns `(?(N)yes|no)` and `(?(<NAME>)yes|no)`
    via new opcode `PCRE_OP_COND` (= 22). Matcher consults saves
    array at runtime to dispatch.
  - Callouts `(?C)` and `(?C<num>)` — observability only via new
    opcode `PCRE_OP_CALLOUT` (= 23) and
    `niyama_pcre_last_callout()` accessor. No callback API.
  - Six new opcodes total (`PCRE_OP_CHAR_CI` = 18,
    `PCRE_OP_BOS` = 19, `PCRE_OP_EOS` = 20,
    `PCRE_OP_ANY_NONL` = 21, `PCRE_OP_COND` = 22,
    `PCRE_OP_CALLOUT` = 23).
  - New error code `PCRE_E_BAD_CONDITION = 8` for unrecognized
    condition forms or unknown named references in
    `(?(...)...)`. The `PCRE_E_CONDITIONAL_UNSUPPORTED = 5`
    slot is **frozen but no longer emitted** — kept reserved per
    ABI freeze rules.
- ADR 0007 — records the v0.7.0 carve, what's in vs. deferred,
  the strict-default behavior change, and the cross-engine
  uniformity gains.
- Tests — 121 new assertions across `tests/{bre,re2,pcre}.tcyr`:
  bre word boundaries (9), bre POSIX classes (28), re2 named
  captures (12), re2 inline flags (12), re2 strict defaults (3),
  pcre POSIX classes (8), pcre inline flags (12), pcre strict
  defaults (3), pcre `\K` (4), pcre branch-reset (8), pcre
  conditional (10), pcre callout (8), plus a handful of supporting
  assertions. Aggregate test count: 362 → 483.
- Fuzz — 22 new assertions across
  `fuzz/{bre,re2,pcre}.fcyr`: extended pattern alphabets to
  exercise the new parser branches (POSIX bracket bodies, inline
  flags, named captures, branch-reset, conditional, callout) and
  invariant checks on duplicate-name rejection (re2 + pcre) and
  bad-condition rejection (pcre). Aggregate fuzz count: 1636 →
  1658.

### Changed

- **niyama_re2 BEHAVIOR CHANGE** — `^`, `$`, and `.` are now
  **strict-by-default** (RE2-spec compliant). `^` matches only at
  pos 0; `$` only at pos len; `.` excludes `\n`. Multi-line
  semantics require `(?m)`; dot-matches-newline requires `(?s)`.
  Pre-v0.7.0 implementations were silently loose. Existing tests
  didn't exercise distinguishing inputs (no `\n`), so no test
  regressed; downstream consumers relying on loose semantics will
  see the change. Pre-surface-freeze (M5) is the right time to
  fix this; M5 freezes semantics until v1.0.
- **niyama_pcre BEHAVIOR CHANGE** — same strict-default fix as re2,
  for the same reason. PCRE-spec compliant.
- niyama_bre's bracket parser routed through the shared
  `_posix_match_class_name` recognizer instead of falling through
  to syntax error on `[[:` prefixes.
- niyama_pcre's bracket parser routed through the shared
  `_posix_match_class_name` recognizer; previously rejected
  POSIX-class brackets with `PCRE_E_SYNTAX`.
- `RE2_NFA_HEADER_SIZE` extended 216 → 256 to make room for the
  name-table offset/count words at offsets 216/224.
- `dist/niyama.cyr` bundle now includes
  `src/posix_classes.cyr` ahead of the engine modules.

### Notes

- niyama_bre and niyama_vim **keep their pre-v0.7.0 loose
  defaults** for `^`/`$`/`.` (vim is loose by spec; POSIX BRE
  matches `grep` traditional behavior). The strict-default fix is
  re2/pcre-only.
- Backreferences `\1`-`\9` in bre and vim **remain rejected**
  per the explicit M1/M4 "potentially post-v1.0; document, don't
  skip" calls. Not revisited in v0.7.0.
- `(?-i)` negated inline flags and `(?i:...)` scoped forms are
  out of scope; the `(?ims)` pattern-wide spelling covers ~95%
  of real-world use.

## [0.6.0] — 2026-05-03

M4 — fifth and final pre-catch-up engine: vim (`niyama_vim_*`).
vim/cyim flavor with all four magicness modes, `\<`/`\>` word
boundaries, `\zs`/`\ze` match-position markers, and POSIX bracket
classes `[[:alpha:]]` etc. Pike NFA matcher (fork of re2) — `\1`-`\9`
backref rejected by default per ADR 0006, flagged for v0.9.0 review
alongside the bre backref question.

### Added

- `src/vim.cyr` — Pike NFA matcher with vim-flavor parser. ~1100
  lines. Mode-dependent character dispatch covers all four magicness
  variants without duplicating engine logic.
- Public ABI mirroring the established per-engine shape:
  - `niyama_vim_compile(pat)` — defaults to `VIM_MODE_MAGIC`.
  - `niyama_vim_compile_opts(pat, mode)` — explicit mode flag.
  - `niyama_vim_match` / `_search` / `_search_at` /
    `_group_start` / `_group_end` / `_last_error`.
- **All four magicness modes** as opts-flag-controlled values:
  - `VIM_MODE_VERY_MAGIC` (= 0): all metachars special bare.
  - `VIM_MODE_MAGIC` (= 1, default): `*` `.` `[` special bare;
    `\(` `\|` `\+` `\?` `\=` `\{` `\}` need backslash.
  - `VIM_MODE_NOMAGIC` (= 2): only `^` `$` special bare; `\.` `\*` `\[`
    for those.
  - `VIM_MODE_VERY_NOMAGIC` (= 3): nearly everything literal; `\^` `\$`
    needed even for anchors.
- vim feature set: `\<`/`\>` word boundaries, `\zs`/`\ze`
  match-position markers, `\d`/`\D`/`\w`/`\W`/`\s`/`\S` predefined
  classes, brace quantifiers `\{n,m\}` greedy AND `\{-n,m\}` lazy
  (vim's lazy syntax), `\+` `\?` `\=` quantifiers (and bare `+` `?`
  `=` in very-magic), `\(...\)` groups (and `(...)` in very-magic),
  `\|` alternation (and `|` in very-magic), bare/escape-flipped
  forms throughout.
- POSIX bracket classes inside `[...]`: `[[:alpha:]]`,
  `[[:digit:]]`, `[[:space:]]`, `[[:upper:]]`, `[[:lower:]]`,
  `[[:alnum:]]`, `[[:blank:]]`, `[[:cntrl:]]`, `[[:graph:]]`,
  `[[:print:]]`, `[[:punct:]]`, `[[:xdigit:]]`. Implementation
  shared with v0.9.0 catch-up for bre/pcre/re2.
- `\zs` resets match-start (overrides implicit start-save). `\ze`
  freezes match-end (parser tracks `_vim_saw_ze` to suppress
  implicit final SAVE 1 so `\ze` wins).
- `\1`-`\9` backreferences **rejected at compile** with
  `VIM_E_BACKREF_UNSUPPORTED`. Decision flagged for v0.9.0 review
  alongside the bre backref question.
- ADR 0006 — niyama_vim engine ABI, matcher architecture, and
  scope. Records the Pike-NFA-not-backtracking decision, the
  four-mode opts surface, the `\zs`/`\ze` SAVE-emission strategy,
  and the deferral list (mid-pattern mode switching, vim's vast
  `\X` escape menagerie, replacement-language helpers).
- `tests/vim.tcyr` — 88 unit tests across 13 groups: per-mode
  parser semantics (×4 modes), `\<`/`\>` boundaries, `\zs`/`\ze`
  match-position semantics, all 12 POSIX bracket classes,
  predefined classes, backref rejection, anchors, invalid mode
  rejection, lazy brace, DoS-resistance.
- `fuzz/vim.fcyr` — 219-assertion harness with mode-coverage sweep
  (every random pattern exercised across all 4 modes), rejection
  invariants (backref, bad mode), and a linear-time adversarial
  pattern.
- `tests/vim.bcyr` — bench harness across all four modes plus
  vim-feature benches.

### Performance floor (M4, x86_64, cyrius 5.8.42)

- `vim_compile_*` (per mode): 3-5 μs.
- `vim_search_magic` / `_very_magic` / `_nomagic` / `_very_nomagic`
  (3-way alt over 75-byte text): 7-8 μs across all modes.
- `vim_search_zs_ze` (`foo\zsbar\zebaz`): ~3 μs.
- `vim_search_posix` (`[[:alpha:]]\+`): ~3 μs.
- `vim_search_word_bound` (`\<word\>`): ~3 μs.

### Changed

- `dist/niyama.cyr` — bundle now includes `src/vim.cyr` alongside
  the four prior engines. `NIYAMA_VERSION` → `"0.6.0"`.
- `src/main.cyr` smoke banner reflects M4 status.

### Deferred (not in M4 — see ADR 0006)

- Mid-pattern mode switching (`\v` / `\m` / `\M` / `\V` mid-pattern).
  Opts-flag-only entry in M4; mid-pattern switching is a v0.9.0
  candidate if asked.
- vim's vast `\X` escape menagerie (`\a`, `\A`, `\l`, `\L`, `\u`,
  `\U`, `\x`, `\X`, `\o`, `\O`, `\h`, `\H`, etc.) — niyama_vim
  ships standard `\d`/`\w`/`\s`; vim-specific extras are post-v1.0
  unless asked.
- Replacement-language helpers (`~`, `&`, `\u`/`\l`/`\U`/`\L`).
  Replacement is a consumer concern; cyim handles its own.

### Roadmap reorg (2026-05-03)

Consolidated 11 features that prior ADRs (0003 / 0004 / 0005) had
deferred unilaterally as "post-v1.0" or "M3.5 candidate" into a new
v0.9.0 (M4.5) catch-up milestone. The rationale: deferrals that
silently shrink what ships in v1.0 are scope decisions belonging to
the user, not to the engine implementer. The v0.9.0 catch-up release
clears those deferrals before the M5 freeze, so the surface that
gets frozen is the surface the roadmap originally promised.

Items consolidated:

- **niyama_re2**: named captures, Unicode property classes `\p{L}`,
  inline flags `(?i)/(?m)/(?s)`.
- **niyama_pcre**: lookbehind, `\p{L}`, POSIX bracket classes,
  recursion, conditional patterns, inline flags, branch-reset
  groups, callouts, `\K`.
- **niyama_bre**: GNU `\<`/`\>` word boundaries, POSIX bracket
  classes (shared implementations with pcre/vim).
- **niyama_fuzzy**: Unicode NFD normalization, exact start-position
  recovery in `_search`.

`niyama_bre` `\1`-`\9` backreferences remain per the user's M1
explicit "potentially post-v1.0; document, don't skip" call —
v0.9.0 is a natural revisit point but not a commitment.

ADRs 0002 / 0003 / 0004 / 0005 updated to point their deferral
sections at v0.9.0; `docs/development/roadmap.md` adds the M4.5
milestone; `docs/development/state.md` updates the "Next" sequencing.
No code changes; no shipped engines affected.

## [0.5.0] — 2026-05-03

M3.5 — fourth engine: fuzzy (`niyama_fuzzy_*`). The one engine in
niyama that isn't regex — Levenshtein edit-distance matching for
shell completion, fuzzy-name lookup, and typo-tolerant command
matching. Per ADR 0005.

### Added

- `src/fuzzy.cyr` — Wagner–Fischer Levenshtein DP with two-row
  optimization. ~300 lines (smallest engine in niyama). Three
  match modes via three named functions.
- Public ABI mirroring niyama_bre / niyama_re2 / niyama_pcre per
  ADR 0002, plus fuzzy-specific options:
  - `niyama_fuzzy_compile(pat)` — default options (max_edits=2).
  - `niyama_fuzzy_compile_opts(pat, max_edits, flags)` — full opts.
  - `niyama_fuzzy_match(h, s)` — anchored full-string fuzzy match.
  - `niyama_fuzzy_search(h, s)` — substring-fuzzy: best contiguous
    slice of `s` within edit distance.
  - `niyama_fuzzy_search_prefix(h, s)` — prefix-fuzzy: pattern is
    a typo-tolerant prefix of `s`. The shell-completion shape.
  - `niyama_fuzzy_distance(h, s)` — full-string distance.
  - `niyama_fuzzy_last_distance()` — distance from the last match
    call. Useful for "match found AND it cost N typos".
  - `niyama_fuzzy_last_error()` — error code from last compile.
- `FUZZY_FLAG_CASE_INSENSITIVE` (= 1) — ASCII case-fold flag.
- ADR 0005 — niyama_fuzzy ABI shape and scope. Records the
  algorithm choice (DP over bitap), the three-mode API, and the
  Unicode-NFD deferral.
- `tests/fuzzy.tcyr` — 45 unit tests across 7 groups: distance
  correctness against known Levenshtein values (kitten/sitting,
  Saturday/Sunday), all three match modes, threshold edges,
  case-insensitive flag, last_distance / last_error
  observability, real-world command-completion sketches.
- `fuzz/fuzzy.fcyr` — 757-assertion harness verifying all five
  Levenshtein **mathematical invariants** on randomized inputs:
  identity (`d(s,s)=0`), symmetry (`d(a,b)=d(b,a)`),
  non-negativity, length bound (`d(a,b) ≤ max(|a|,|b|)`), triangle
  inequality (`d(a,c) ≤ d(a,b)+d(b,c)`). Plus the no-crash sweep
  and compile-error invariants.
- `tests/fuzzy.bcyr` — bench harness covering compile, distance,
  match, search (substring + prefix), case-insensitive, and a
  larger-pattern stress.

### Performance floor (M3.5, x86_64, cyrius 5.8.42)

- `fuzzy_compile_*` — ~1 μs.
- `fuzzy_distance` (6-byte pattern, 5-byte text): ~1 μs.
- `fuzzy_distance` (6-byte pattern, 30-byte text): ~3 μs.
- `fuzzy_match`: ~1 μs.
- `fuzzy_search_short` (6-byte pattern, 26-byte text): ~3 μs.
- `fuzzy_search_long` (6-byte pattern, 256-byte text): ~17 μs.
- `fuzzy_search_prefix`: ~2 μs.
- `fuzzy_case_insensitive`: ~1 μs.
- `fuzzy_medium_pattern_distance` (25-byte pattern, 46-byte text):
  ~15 μs.

### Changed

- `dist/niyama.cyr` — bundle now includes `src/fuzzy.cyr` alongside
  `src/bre.cyr`, `src/re2.cyr`, and `src/pcre.cyr`.
  `NIYAMA_VERSION` → `"0.5.0"`.
- `src/main.cyr` smoke banner reflects M3.5 status.

### Deferred (not in M3.5 — see ADR 0005)

- Unicode NFD normalization (`FUZZY_FLAG_UNICODE_NFD`) — needs
  ~25KB Unicode decomposition table; ASCII-heavy AGNOS consumers
  don't benefit yet. Post-v1.0.
- Exact start-position recovery in `_search` — currently returns
  `end - len(pat)` clamped. Heuristic covers ≥90% of consumer
  cases; M5 may revisit if asked.

## [0.4.0] — 2026-05-03

M3 — third engine: pcre (`niyama_pcre_*`). Backtracking matcher (the
first non-Pike-NFA engine in niyama) bringing the features re2
deliberately rejects: backreferences, lookahead, atomic groups, named
captures, possessive quantifiers. Catastrophic-backtracking risk is
mitigated by an explicit step-limit guard with a configurable budget
(default 1M steps) and a hard recursion-depth bound (256). Per ADR
0004.

### Added

- `src/pcre.cyr` — backtracking matcher with PCRE-flavor parser,
  ~1100 lines. New opcodes: `PCRE_OP_BACKREF`, `PCRE_OP_LOOKAHEAD`,
  `PCRE_OP_NLOOKAHEAD`, `PCRE_OP_LOOKAHEAD_END`, `PCRE_OP_ATOMIC`,
  `PCRE_OP_ATOMIC_END`. Same instruction layout as bre/re2 for
  shared opcodes.
- Public ABI mirroring niyama_bre / niyama_re2 plus pcre-specific
  extensions:
  - `niyama_pcre_compile` / `_match` / `_search` / `_search_at`
  - `niyama_pcre_group_start` / `_group_end` (groups 0..9)
  - `niyama_pcre_group_by_name(nfa, name)` — named-capture lookup
  - `niyama_pcre_last_error()` — frozen error code set
  - `niyama_pcre_set_step_limit(n)` — configurable step budget
  - `niyama_pcre_last_step_count()` — observability hook
- **PCRE feature set in M3**: ERE base (literals, `.`, anchors,
  `\d`/`\w`/`\s`/`\b`, classes, `*` `+` `?` `{n,m}`, lazy,
  alternation, capturing + non-capturing), plus:
  - **Backreferences `\1`-`\9`** — the headline PCRE feature.
  - **Lookahead `(?=...)` and `(?!...)`** — variable-width.
  - **Atomic groups `(?>...)`** — no internal backtracking.
  - **Possessive quantifiers `*+`, `++`, `?+`, `{n,m}+`** —
    desugared to atomic-wrapping at compile.
  - **Named captures `(?<name>...)` and `(?P<name>...)`** — both
    syntaxes; lookup by name. Up to 9 named (shared with positional).
  - Step-limit + depth-limit catastrophic-backtracking guard.
- ADR 0004 — niyama_pcre engine ABI shape, matcher architecture,
  and scope. Records the backtracking-vs-Pike-NFA decision, the
  step-limit semantics, and the deferral list.
- `tests/pcre.tcyr` — 83 unit tests across 13 groups, including
  backref correctness, lookahead semantics, atomic-blocks-backtracking
  demo, named-capture lookup, all 7 deferred-feature rejection codes,
  and the step-limit guard kicking in on `(a+)+b` against 25 'a's.
- `fuzz/pcre.fcyr` — 229-assertion harness with adversarial pattern
  generator, every rejection invariant, and 4 catastrophic-backtracking
  patterns under tight step limit.
- `tests/pcre.bcyr` — bench harness covering compile + search +
  PCRE-specific features + the bounded-DoS bench (`(a+)+b` on 30
  'a's with `step_limit=50k` terminates in ~2.4ms).

### Performance floor (M3, x86_64, cyrius 5.8.42)

- `pcre_compile_*` — 4-5 μs avg (literal, email-class, backref,
  lookahead).
- `pcre_search_literal` (256-byte input): ~17 μs.
- `pcre_search_email`: ~9 μs.
- `pcre_search_alt` (3-way alt): ~61 μs.
- `pcre_backref` (`(\w+) \1` on `hello hello world`): ~2 μs.
- `pcre_lookahead` (`\w+(?=@)` on 256-byte input): ~180 μs (largest
  search bench — lookahead validates against multiple match start
  positions).
- `pcre_atomic` (`(?>a*)b` on `aaaaaaaaaaaaab`): ~3 μs.
- `pcre_named_captures`: ~3 μs.
- **Catastrophic-backtracking guard**: `(a+)+b` against 30 'a's with
  no terminator, `step_limit=50000` — ~2.4 ms. Without the limit
  this pattern would explore ~2^30 paths (would never terminate in
  practice).

### Changed

- `dist/niyama.cyr` — bundle now includes `src/pcre.cyr` alongside
  `src/bre.cyr` and `src/re2.cyr`. `NIYAMA_VERSION` → `"0.4.0"`.
- `src/main.cyr` smoke banner reflects M3 status.

### Deferred (not in M3 — see ADR 0004 for rationale)

- Lookbehind `(?<=...)` `(?<!...)` — needs fixed-width analysis;
  M3.5 candidate if a consumer asks. Compile rejects with
  `PCRE_E_LOOKBEHIND_UNSUPPORTED`.
- Unicode property classes `\p{L}` — needs Unicode database. Rejects
  with `PCRE_E_UNICODE_PROP_UNSUPPORTED`.
- POSIX bracket classes `[:alpha:]` — deferred to M4 (vim flavor
  inherits the same semantics).
- Recursion `(?R)` `(?P>name)` — `PCRE_E_RECURSION_UNSUPPORTED`.
- Conditional patterns `(?(...)...)` — `PCRE_E_CONDITIONAL_UNSUPPORTED`.
- Inline flags `(?i)` `(?m)` `(?s)` — generic `PCRE_E_SYNTAX`.

## [0.3.0] — 2026-05-03

M2 — second engine: re2 (`niyama_re2_*`). Linear-time Pike NFA matcher
with ERE-flavor parser and **explicit compile-time rejection of every
feature that would break the linear-time guarantee**. Each
non-regular construct gets its own error code so consumers know
exactly which engine to fall back to (niyama_pcre at M3). Per ADR
0003.

### Added

- `src/re2.cyr` — Pike NFA matcher with ERE syntax: `\d` `\D` `\w`
  `\W` `\s` `\S` `\b` `\B`, alternation `|`, `(...)` capturing
  groups, `(?:...)` non-capturing, greedy AND lazy quantifiers
  (`*` `+` `?` `{n,m}` and lazy variants). Same Pike NFA matcher
  kernel as niyama_bre — the linear-time guarantee is structural.
- Public ABI: `niyama_re2_compile`, `niyama_re2_match`,
  `niyama_re2_search`, `niyama_re2_search_at`,
  `niyama_re2_group_start`, `niyama_re2_group_end`,
  `niyama_re2_last_error`. Mirrors `niyama_bre_*` shape per ADR
  0002.
- **Compile-time rejection** of features that would break linear
  time, each with its own error code:
  - `RE2_E_BACKREF_UNSUPPORTED` (= 2) — `\1`-`\9` backreferences.
  - `RE2_E_LOOKAROUND_UNSUPPORTED` (= 3) — `(?=...)` `(?!...)`
    `(?<=...)` `(?<!...)` lookaround.
  - `RE2_E_ATOMIC_UNSUPPORTED` (= 4) — `(?>...)` atomic groups.
  - `RE2_E_RECURSION_UNSUPPORTED` (= 5) — `(?R)` `(?P>name)`
    recursion / subroutine calls.
  - `RE2_E_TOO_LARGE` (= 6) — pattern compile exceeds instruction
    or class limits.
- ADR 0003 — niyama_re2 engine ABI shape and scope. Records the
  ERE feature set, the linear-time guarantee, the rejection
  contract, and the deferred-to-post-M3 named-capture decision.
- `tests/re2.tcyr` — 76 unit tests across 11 feature groups,
  including each rejection error code AND adversarial linear-time
  patterns (`(a|a)*b`, `(a*)*b`, Cox's `a?{30}a{30}` adversary,
  deep alternation × repetition).
- `fuzz/re2.fcyr` — 221-assertion harness, including the four
  rejection-invariant checks (every pattern matching `\1`/`(?=`/
  `(?>`/`(?R` MUST yield the corresponding error code).
- `tests/re2.bcyr` — bench harness with **dedicated DoS-resistance
  benches**: `(a|a)*b` and `(a*)*b` against 200-`a` inputs that
  would DoS a backtracking engine.

### Performance floor (M2, x86_64, cyrius 5.8.42)

- `re2_compile_*` — 3-5 μs avg (literal, alt, email-class).
- `re2_search_literal` (256-byte input): ~44 μs.
- `re2_search_alt` (3-way alt over 256-byte input): ~73 μs.
- `re2_search_email`: ~15 μs.
- **DoS-resistance** (the headline numbers — these would never
  terminate on a backtracking engine):
  - `(a|a)*b` against 200 `a`s, no match: ~84 μs.
  - `(a*)*b` against 200 `a`s, no match: ~60 μs.
  - Cox's `a?{30}a{30}` adversary, match: ~201 μs.

### Changed

- `dist/niyama.cyr` — bundle now includes `src/re2.cyr` alongside
  `src/bre.cyr`. `NIYAMA_VERSION` → `"0.3.0"`.
- `src/main.cyr` smoke banner reflects M2 status.

### Deferred (not in M2)

- Named captures `(?P<name>...)` / `(?<name>...)` — deferred to
  post-M3. Both re2 and pcre will share the named-capture API
  surface; designing it once with both engines in hand avoids
  shipping it twice.
- Unicode property classes `\p{L}` — M2 is ASCII-only.
- Inline flags `(?i)` `(?m)` `(?s)` — post-v1.0 unless asked.

## [0.2.0] — 2026-05-03

M1 — first engine shipped: POSIX BRE (`niyama_bre_*`). Per ADR 0002,
ABI mirrors stdlib `regex_*` shape; `\1`-`\9` backreferences are
rejected at compile time with `BRE_E_BACKREF_UNSUPPORTED` (deferred
to potentially post-v1.0 — explicit reject + document, never silent
skip).

### Added

- `src/bre.cyr` — POSIX BRE engine. Forks the cyrius stdlib
  `lib/regex.cyr` Pike NFA / Thompson construction (instruction
  model, class bitmap, matcher) with a BRE-flavor parser. All
  globals `_bre_*`-prefixed for collision-free coexistence with
  `lib/regex.cyr` in the same program.
- Public ABI: `niyama_bre_compile`, `niyama_bre_match`,
  `niyama_bre_search`, `niyama_bre_search_at`,
  `niyama_bre_group_start`, `niyama_bre_group_end`,
  `niyama_bre_last_error`. Error codes frozen at M1: `BRE_E_OK` (0),
  `BRE_E_SYNTAX` (1), `BRE_E_BACKREF_UNSUPPORTED` (2),
  `BRE_E_TOO_LARGE` (3), `BRE_E_BAD_ANCHOR` (4 — reserved).
- POSIX BRE features: literals, `.`, `*`, `\(...\)` capturing groups
  (1..9), `\{n,m\}` / `\{n,\}` / `\{n\}` quantifiers, `^` start
  anchor (only at byte 0), `$` end anchor (only at end), `[...]` /
  `[^...]` bracket expressions with ranges, common backslash
  escapes (`\.` `\*` `\\` `\n` `\t` etc.).
- POSIX-faithful literal-by-default for `+`, `?`, `(`, `)`, `{`,
  `}`, `|`. `^`/`$` are literal in mid-pattern positions.
- ADR 0002 — niyama_bre engine ABI shape and scope. Records ABI
  surface, error-code numbering (frozen ABI at M1), backref
  rejection policy + post-v1.0 reconsideration path.
- `tests/bre.tcyr` — 68 unit tests covering literals, dot, star,
  POSIX literal-by-default for `+`/`?`, anchor placement, bracket
  expressions, groups + brace quantifiers, escapes, backref
  rejection, syntax error paths, search semantics, and a
  catastrophic-backtracking-class adversarial pattern (asserts
  linear-time DoS-resistance).
- `fuzz/bre.fcyr` — randomized fuzz harness, 200-iter sweep over
  metachar-heavy random patterns; smoke corpus drawn from past
  stdlib regex bug-fix history (3-way alt regression at v5.7.18,
  body-pc re-entry regression).
- `tests/bre.bcyr` — bench harness across compile + search paths.

### Performance floor (M1, x86_64, cyrius 5.8.42)

- `bre_compile_*` — ~3 μs avg (literal, dot-star, quantifier, group).
- `bre_search_literal_hit` (256-byte input, 6-byte needle): ~44 μs.
- `bre_search_literal_miss` (22-byte input): ~9 μs.
- `bre_search_dot_star` (256-byte input, `.*needle.*`): ~112 μs.
- `bre_search_anchored` (`^needle`): ~2 μs (anchor short-circuits).
- `bre_search_group` (256-byte input, two captures): ~16 μs.

Floor recorded for M5 hardening regression detection.

### Changed

- Cyrius pin bumped: `5.7.24` → `5.8.42` (`cyrius.cyml [package].cyrius`).
- `dist/niyama.cyr` — placeholder replaced with the M1 bundle
  (single-include over `src/bre.cyr`). `NIYAMA_VERSION` now `"0.2.0"`.

### Deferred (not in M1)

- `\1`-`\9` backreferences — rejected at compile per ADR 0002.
  Patterns needing backrefs should use `niyama_pcre` (M3); BRE
  backref support is potentially post-v1.0 work, gated on a real
  consumer ask.
- GNU `\<` / `\>` word boundaries — deferred to M4 (vim flavor
  inherits the same semantics).
- `[:alpha:]` POSIX bracket character classes — deferred to M4.

## [0.1.0] — 2026-04-28

Initial scaffold. Repo positioning, doc-tree, ADR 0001 (sandhi-pattern
positioning + fold lifecycle), roadmap to v1.0. No engines shipped
yet — engine work begins at M1 (POSIX BRE).

### Added

- Project scaffold via `cyrius init niyama` (first-party-standards
  conformance: VERSION, cyrius.cyml, CLAUDE.md, CHANGELOG.md,
  README.md, LICENSE, CI workflows, doc-tree).
- README.md positioning: additional-regex-engines repo for the
  AGNOS-lineage Cyrius ecosystem, sandhi-pattern lifecycle, M0–v1.0
  engine roadmap, planned consumers (cyim, owl, agnoshi, daimon).
- ADR 0001 — niyama as the additional-engines repo following the
  sandhi-pattern fold lifecycle. Records:
  - Why one foundational engine in cyrius stdlib + additional engines
    in niyama (rather than per-engine repos or stdlib expansion).
  - The fold-back gate (≥2 long-horizon consumers + 1.0.0 + frozen
    surface + explicit fold ADR per sandhi ADR 0002 template).
  - Speculative cyrius 5.8.0 fold target (CONDITIONAL on consumer
    count — not a deadline).
- `docs/development/roadmap.md` — M0 (scaffold, done), M1 (bre — first
  engine, picked to shake out dispatch surface), M2 (re2, DoS-safe),
  M3 (pcre, largest fuzz target), M3.5 (fuzzy, Levenshtein), M4 (vim
  flavor), M5 (hardening + freeze), v1.0 (fold-ready).
- `docs/development/state.md` — initial scaffold snapshot.
- `dist/niyama.cyr` — placeholder for the fold-ready single-file
  artifact (sandhi precedent: `dist/sandhi.cyr` is what stdlib
  vendored byte-identical at the fold).
