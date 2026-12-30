# niyama Public API Reference

Consolidated public-surface reference for niyama v1.x. **Frozen
per ADR 0010 — Surface freeze.** Changes are additive only: new
symbols at the next free slot, existing values immutable. v1.x
patches cannot extend the surface; a v1.x minor can, with an ADR —
1.2.0 added bre backreferences, bre step-limit controls and
`niyama_re2_compile_opts` (ADR 0013). 1.2.6 is a patch and an exception: it
added the flag bit `RE2_FLAG_GNU_ANCHORS` and accepts three kinds of BRE that
were refused (ADR 0015). 1.3.0 changes answers and refuses patterns that
compiled; [ADR 0016](../adr/0016-each-flavors-own-escapes-ranges-and-counts.md) lists them.

For *why* the API is shaped this way, see the per-engine ADRs
(0002-0006) and ADR 0010. For implementation details (matcher
loops, opcode encoding, internal helpers), see `docs/architecture/`.

## Conventions

- **Return value `0`** from a `_compile` function = compile failure.
  Read `niyama_<engine>_last_error()` for the error code.
- **Return value `-1`** from `_search` / `_search_at` / `_group_*`
  = no match / unparticipated group. After a call that found nothing every
  group is `-1` (since 1.3.0; the spans of the match before stayed).
- **Return value `0` or `1`** from `_match` / `_search_prefix` =
  no match / match (boolean).
- All position values are **byte offsets** into the input string,
  not codepoint indices.
- All public functions take inputs as **NUL-terminated `cstring`**
  pointers; inputs are read but never written.
- **An escape that an engine does not have does not compile** (since 1.3.0):
  `_E_BAD_ESCAPE`. A backslash before a character that is neither a letter nor
  a digit is that character, where the flavor means nothing by it. The table
  of all escapes is in
  [ADR 0016 § 2](../adr/0016-each-flavors-own-escapes-ranges-and-counts.md#2-an-escape-that-an-engine-does-not-have-is-refused).
- **A range that is none does not compile** (since 1.3.0): `[z-a]` is
  `_E_SYNTAX` in all four engines.

## niyama_bre — POSIX BRE (Basic Regular Expressions)

POSIX BRE with the GNU operators `grep -G` / `sed` users write
(ADR 0002, ADR 0013). Leftmost-longest. Pike NFA, linear-time, for
every pattern without a backreference; a pattern with `\1`–`\9` runs on a
step-limited backtracker (since 1.2.0).

Syntax: `.` `[...]` `[[:class:]]` `*` `\{m,n\}` (`\{,n\}` too)
`\(...\)` `\1`–`\9`, and the GNU `\+` `\?` `\|` `\w` `\W` `\s` `\S`
`\b` `\B` `\<` `\>` `` \` `` `\'`. `^` is an anchor at the start of a
branch (pattern start, after `\(`, after `\|`) and `$` at the end and
before `\)` / `\|`; both are literals elsewhere. At the start of a branch
and right after an anchor, `*` `\+` `\?` are literals. Quantifiers stack.
A pattern may have any number of groups since 1.2.6. The first nine are
captured; from the tenth `\(` on a group only groups: no `\N` names it, and
`niyama_bre_group_start` answers `-1` for it.
`\n` `\r` `\t` `\a` `\f` `\v` are the characters, as in GNU sed, and `\0` is
NUL; a backslash before any other letter is refused, `\d` too (since 1.3.0). In
a bracket a backslash is a character: `[^\/]` leaves out a backslash and a
slash. `[[.a.]]` and `[[=a=]]` are an a (since 1.3.0); the name in one is a
single byte, so `[[.space.]]` is `BRE_E_SYNTAX`.

| Function | Returns | Notes |
|----------|---------|-------|
| `niyama_bre_compile(pat)` | nfa pointer or `0` | error via `_last_error()` |
| `niyama_bre_match(nfa, s)` | `0` / `1` | match search starting at pos 0 |
| `niyama_bre_search(nfa, s)` | offset or `-1` | first match offset in `s` |
| `niyama_bre_search_at(nfa, s, len, from)` | offset or `-1` | first match starting at `from` |
| `niyama_bre_group_start(nfa, n)` | offset or `-1` | group n start (group 0 = whole match) |
| `niyama_bre_group_end(nfa, n)` | offset or `-1` | group n end |
| `niyama_bre_last_error()` | `BRE_E_*` | the last compile's code, or (since 1.2.0) the last match / search's (`OK` or `STEP_LIMIT`) |
| `niyama_bre_set_step_limit(n)` | `0` | **1.2.0** — backreference matcher budget per call; default 1_000_000; per-process |
| `niyama_bre_last_step_count()` | step count | **1.2.0** — `0` when the call ran on the Pike VM |

**Error codes**: `BRE_E_OK = 0`, `BRE_E_SYNTAX = 1`,
`BRE_E_BACKREF_UNSUPPORTED = 2` (**reserved** since 1.2.0 — never
emitted), `BRE_E_TOO_LARGE = 3`, `BRE_E_BAD_ANCHOR = 4` (reserved),
`BRE_E_BAD_BACKREF = 5` (**1.2.0** — `\N` names a group not closed at
that point in its branch), match-time `BRE_E_STEP_LIMIT = 6` (**1.2.0** —
the backreference matcher's budget or stack ran out; the match / search
answers no match / `-1`, and a search does not try later starts),
`BRE_E_BAD_ESCAPE = 7` (**1.3.0**).

**Limits**: `BRE_MAX_INSTRS = 4096`, `BRE_MAX_CLASSES = 64`,
`BRE_MAX_SAVES = 20` (10 groups × 2). Since 1.2.6 groups nest at most
1,000 deep and a `\{n,m\}` count goes to 32,767 (it was 1,000), both
`BRE_E_TOO_LARGE` beyond; what binds first is the program, so `a\{4000\}`
compiles and `a\{5000\}` does not. Patterns at boundary error
with `BRE_E_TOO_LARGE` or `BRE_E_SYNTAX`. The backreference matcher's
stack starts at 32 KB and grows to at most 2^24 words; it holds at most 2
words per step, so under the default budget it stays under ~16 MB. Since
1.2.1 a backreference compare costs one step plus one per 32 bytes it
compares, so the budget bounds time as well as steps. (Through 1.2.5 the
whole group was charged, also when it no longer fitted or differed at its
first byte.) The budget is per
call and every start offset of a search draws on it: a linear-time pattern
such as `\([0-9]\)\1` runs out on a subject of a few hundred KB and answers
-1 with `BRE_E_STEP_LIMIT`. Check `last_error()`, or raise the limit.

## niyama_re2 — RE2 flavor (linear-time-guaranteed)

Pike NFA, codepoint-stepped. ERE flavor + linear-time guarantee on
untrusted input (per ADR 0003).

| Function | Returns | Notes |
|----------|---------|-------|
| `niyama_re2_compile(pat)` | nfa pointer or `0` | leftmost-first, as RE2 |
| `niyama_re2_compile_opts(pat, flags)` | nfa pointer or `0` | **1.2.0** — the flags below, added up |
| `niyama_re2_match(nfa, s)` | `0` / `1` | |
| `niyama_re2_search(nfa, s)` | offset or `-1` | |
| `niyama_re2_search_at(nfa, s, len, from)` | offset or `-1` | |
| `niyama_re2_group_start(nfa, n)` | offset or `-1` | |
| `niyama_re2_group_end(nfa, n)` | offset or `-1` | |
| `niyama_re2_group_by_name(nfa, name)` | group_idx or `-1` | for `(?<name>...)` / `(?P<name>...)` |
| `niyama_re2_last_error()` | `RE2_E_*` | |

**Flags** (of `niyama_re2_compile_opts`; they hold for every call on the NFA):
- `RE2_FLAG_LONGEST = 1` (**1.2.0**): leftmost-longest, as Google RE2's
  `longest_match`.
- `RE2_FLAG_GNU_ANCHORS = 2` (**1.2.6**): `\<` and `\>` are the start and the
  end of a word, `` \` `` and `\'` the start and the end of the subject, as in
  GNU's ERE. Without it, as in `niyama_re2_compile`, each of the four is the
  character behind the `\`: `\<foo` finds `<foo` and does not find `foo`.

`grep -E` is both: `RE2_FLAG_LONGEST + RE2_FLAG_GNU_ANCHORS`.

**Error codes**: `RE2_E_OK = 0`, `RE2_E_SYNTAX = 1`,
`RE2_E_BACKREF_UNSUPPORTED = 2` (structural — guarantees linear time),
`RE2_E_LOOKAROUND_UNSUPPORTED = 3`, `RE2_E_ATOMIC_UNSUPPORTED = 4`,
`RE2_E_RECURSION_UNSUPPORTED = 5`, `RE2_E_TOO_LARGE = 6`,
`RE2_E_DUPLICATE_NAME = 7`, `RE2_E_BAD_PROPERTY = 8`,
`RE2_E_INVALID_FLAGS = 9` (**1.2.0** — unknown `compile_opts` flag bit),
`RE2_E_BAD_ESCAPE = 10` (**1.3.0** — `\A`, `\z`, `\x41`, `\Q`, `\C` and any
other that is not in the table).

A search is one O(N × M) pass (since 1.2.0; it restarted at every byte
offset before) and starts a match only on a codepoint boundary.

**Brackets** (since 1.3.0): a character past ASCII is one character, and a range
goes by characters: `[é]` takes é alone, `[α-ω]` the 25 small letters. (It was
their bytes.) `\d`, `\w` and `[:alpha:]` are ASCII. Under `(?i)` every form of
such a letter is one.

**Limits**: same as bre, plus `RE2_MAX_NAMES = 9`,
`RE2_NAME_MAX_LEN = 31`, and 4,096 characters and ranges past ASCII in the
brackets of a pattern. Groups nest at most 1,000 deep (since 1.2.1, as in
Google RE2 and Go); deeper is `RE2_E_TOO_LARGE`. Repetition counts above
1,000 are `RE2_E_TOO_LARGE` however many digits they have (they wrapped
before 1.2.1), an open one, `{1001,}`, too (since 1.3.0).

## niyama_pcre — Perl-compatible (backtracking)

Backtracking matcher, bounded by the step limit (ADR 0004). Since 1.1.0
its backtrack state lives on an explicit heap stack (ADR 0012), so how far
it can backtrack does not depend on the subject's length.

| Function | Returns | Notes |
|----------|---------|-------|
| `niyama_pcre_compile(pat)` | nfa pointer or `0` | |
| `niyama_pcre_match(nfa, s)` | `0` / `1` | |
| `niyama_pcre_search(nfa, s)` | offset or `-1` | |
| `niyama_pcre_search_at(nfa, s, len, from)` | offset or `-1` | |
| `niyama_pcre_group_start(nfa, n)` | offset or `-1` | |
| `niyama_pcre_group_end(nfa, n)` | offset or `-1` | |
| `niyama_pcre_group_by_name(nfa, name)` | group_idx or `-1` | |
| `niyama_pcre_last_error()` | `PCRE_E_*` | the last compile's code, or the last match / search's (`OK` or `DEPTH_EXCEEDED`) |
| `niyama_pcre_set_step_limit(n)` | `0` | default 1_000_000; per-process |
| `niyama_pcre_last_step_count()` | step count | observability |
| `niyama_pcre_last_callout()` | callout num or `-1` | for `(?C<num>)` |

**Error codes**: `PCRE_E_OK = 0`, `PCRE_E_SYNTAX = 1`. Slots 2-5
are reserved-but-unused (former `LOOKBEHIND_UNSUPPORTED`,
`UNICODE_PROP_UNSUPPORTED` (now narrowed to inside `[...]` only),
`RECURSION_UNSUPPORTED`, `CONDITIONAL_UNSUPPORTED`); slot 3 still
emitted for `[\p{L}]`-style char-class composition. Live codes:
`PCRE_E_TOO_LARGE = 6`, `PCRE_E_DUPLICATE_NAME = 7`,
`PCRE_E_BAD_CONDITION = 8`, `PCRE_E_BAD_PROPERTY = 9`,
`PCRE_E_LOOKBEHIND_VARWIDTH = 10`, `PCRE_E_BAD_RECURSION_REF = 11`,
`PCRE_E_BAD_ESCAPE = 13` (**1.3.0** — `\A`, `\z`, `\x41`, `\R`, `\h`, `\v`, `\Q`,
`\g1` and any other that is not in the table, and `\1` with a digit behind it).
Match-time: `PCRE_E_DEPTH_EXCEEDED = 12` — the backtrack stack hit its
ceiling; the match / search answers no match / `-1` (a search does not
try later starts). Unreachable under the default step limit.

**Limits**: same as bre/re2, plus `PCRE_MAX_NAMES = 9`,
`PCRE_NAME_MAX_LEN = 31`. Default `_pcre_step_limit = 1_000_000`
(configurable). The backtrack stack starts at 32 KB and grows to at most
128 MB (2^24 words); a match holds at most 3 words per step, so under the
default step limit it stays under ~24 MB. The 1.0.x depth limit of 256 is
gone (ADR 0012). Since 1.2.1: groups nest at most 250 deep (PCRE2's
default), deeper is `PCRE_E_TOO_LARGE`; counts no longer wrap; and a
backreference compare costs one step plus one per 32 bytes compared (since
1.2.6 no longer for the bytes behind the first that differs).
Since 1.2.4 a conditional `(?(N)…)` counts as a group there. Since 1.3.0 the
ceiling of 1,000 for a count holds for an open one, `{1001,}`, too.

**Subroutines** (since 1.2.4): `(?P>NAME)` runs the named group's body once,
however the group itself is quantified. `(?<NAME>…){0}` defines a body to call
and matches nothing where it stands; a `{0}` atom that holds a capturing group
counts toward `PCRE_MAX_INSTRS`.

**Groups** (since 1.3.0): a group is set when it closes. `\1` inside group 1 is
the text of the round before, so `(?:(a|b\1)x)+` takes all of `axbax`, and
`(?(1)…)` inside it asks for the round before. A condition on a group that the
pattern does not have is `PCRE_E_BAD_CONDITION`; the group may come later. A
backreference under `(?i)` finds its text in either case. It costs a step more
for each character past ASCII. For a backreference a `(?i)` ends with its group,
as in PCRE2; for letters and brackets it holds to the end of the pattern.

## niyama_fuzzy — Levenshtein edit-distance

Wagner-Fischer DP, two-row optimized. Not a regex (per ADR 0005).

| Function | Returns | Notes |
|----------|---------|-------|
| `niyama_fuzzy_compile(pat)` | handle or `0` | default k=2, no flags |
| `niyama_fuzzy_compile_opts(pat, max_edits, flags)` | handle or `0` | |
| `niyama_fuzzy_match(h, s)` | `0` / `1` | distance ≤ max_edits |
| `niyama_fuzzy_search(h, s)` | start_offset or `-1` | substring fuzzy |
| `niyama_fuzzy_search_prefix(h, s)` | `0` / `1` | prefix fuzzy |
| `niyama_fuzzy_distance(h, s)` | distance | full-string Levenshtein |
| `niyama_fuzzy_last_distance()` | distance | from most recent call |
| `niyama_fuzzy_last_error()` | `FUZZY_E_*` | |

**Flags**: `FUZZY_FLAG_CASE_INSENSITIVE = 1` (ASCII fold),
`FUZZY_FLAG_UNICODE_NFD = 2` (NFD-normalize pat + input; byte-identical to
stdlib `str_normalize(_, NFD)`, on fixed buffers since 1.2.1).

**Error codes**: `FUZZY_E_OK = 0`, `FUZZY_E_PATTERN_TOO_LONG = 1` (also a
refused allocation at compile, since 1.2.1), `FUZZY_E_INVALID_THRESHOLD = 2`,
`FUZZY_E_NFD_OVERFLOW = 3`, `FUZZY_E_TEXT_TOO_LONG = 4` (**v1.0.9**, a
call-time code; see Limits).

**Limits**: `FUZZY_MAX_PAT_LEN = 256`, `FUZZY_MAX_TEXT_LEN = 4096`
(**v1.0.9**: a subject over this limit is now REJECTED with
`FUZZY_E_TEXT_TOO_LONG = 4` rather than silently truncated. The check runs
*after* NFD normalization, so a subject inside the limit that decomposes past
it is also rejected. `niyama_fuzzy_distance` returns `-1`,
`niyama_fuzzy_match` / `_search_prefix` return 0, `niyama_fuzzy_search`
returns `-1`. Under `FUZZY_FLAG_UNICODE_NFD` the offset from
`niyama_fuzzy_search` indexes the CALLER's string, not the normalized
buffer.),
`FUZZY_DEFAULT_K = 2`.

**Note**: no `_search_at` — substring-search-from-offset requires
slicing the input externally (post-fold candidate).

## niyama_vim — vim/cyim flavor

Pike NFA, codepoint-stepped. vim/cyim flavor, 4 magicness modes
(per ADR 0006).

| Function | Returns | Notes |
|----------|---------|-------|
| `niyama_vim_compile(pat)` | nfa pointer or `0` | default mode = MAGIC |
| `niyama_vim_compile_opts(pat, mode)` | nfa pointer or `0` | mode ∈ {VERY_MAGIC, MAGIC, NOMAGIC, VERY_NOMAGIC} |
| `niyama_vim_match(nfa, s)` | `0` / `1` | |
| `niyama_vim_search(nfa, s)` | offset or `-1` | |
| `niyama_vim_search_at(nfa, s, len, from)` | offset or `-1` | |
| `niyama_vim_group_start(nfa, n)` | offset or `-1` | |
| `niyama_vim_group_end(nfa, n)` | offset or `-1` | |
| `niyama_vim_last_error()` | `VIM_E_*` | |

A search is one O(N × M) pass (since 1.2.1; it restarted at every byte
offset before) and starts a match only on a codepoint boundary. It returns
the offset of the attempt that matched; with `\zs` the match itself starts
later, at `niyama_vim_group_start(nfa, 0)`.

**Modes**: `VIM_MODE_VERY_MAGIC = 0`, `VIM_MODE_MAGIC = 1` (default),
`VIM_MODE_NOMAGIC = 2`, `VIM_MODE_VERY_NOMAGIC = 3` (ADR 0006; this table
had them reversed until 1.2.1).

**Error codes**: `VIM_E_OK = 0`, `VIM_E_SYNTAX = 1`,
`VIM_E_BACKREF_UNSUPPORTED = 2` (per ADR 0009 — post-fold revisit
candidate via cyrius stdlib), `VIM_E_INVALID_MODE = 3`,
`VIM_E_TOO_LARGE = 4`, `VIM_E_BAD_PROPERTY = 5`, `VIM_E_BAD_ESCAPE = 6`
(**1.3.0** — `\a`, `\e`, `\x`, `\_s`, `\%[]`, `\@=`, `\&`, `~` and any other that
is not in the table).

**Quantifiers** (since 1.3.0): in the braces stand `n`, `n,m`, `n,`, `,m` or
nothing, with a `-` in front for the shortest match; `\}` and `}` close them, and
two counts in the wrong order are swapped. An atom takes one quantifier: `a**` is
`VIM_E_SYNTAX`, and so is one with nothing in front of it, but magic's bare `*`,
which is a star.

**Brackets** (since 1.3.0): a backslash is a character, but before `\` `]` `^` `-`
and in `\n` `\r` `\t`. Before any other letter or digit it is refused, `[\w]` too.
A character past ASCII is one character, as in re2.

**Anchors** (since 1.3.0): `^` is one at the start of a branch (the pattern's
start, after `\(` and `\|`) and after a `\n`, `$` at its end (the pattern's end,
before `\)` and `\|`) and before a `\n`; elsewhere they are the characters. In very
magic, and as `\^` and `\$` in very nomagic, they are anchors anywhere. Behind an
anchor `^` a `*` is a star.

**Very magic** (since 1.3.0): `<` and `>` are the ends of a word, and `\<` `\>`
`\+` `\?` `\=` the characters. A `*` in front and a `}` that closes nothing are
characters too.

**Words** (since 1.3.0): `\<` and `\>` take a letter, a mark or a number past
ASCII for a word character, and Han, Hiragana, Katakana and Hangul each for a
word of its own ([ADR 0016 § 5](../adr/0016-each-flavors-own-escapes-ranges-and-counts.md#5-the-rules-of-each-flavor)).
`\w` is ASCII, as in vim.

**`\zs` and `\ze`** (since 1.3.0): a `\ze` on a branch that did not match does not
count, and a `\ze` left of the `\zs` makes the match empty at the `\zs`.

**Limits**: 4,096 instructions, 64 classes, 9 groups, counts to 1,000, as re2.

## Cross-engine: shared modules used at runtime

The following functions live in shared modules. Consumers vendoring
`dist/niyama.cyr` get them transparently. Listed here because some
appear at the public surface as required dependencies.

### From `lib/unicode/` (cyrius stdlib ≥ 5.8.65)

- `unicode_category(cp)` — used by re2/pcre/vim's `\p{NAME}` /
  `\P{NAME}` matcher, and since 1.3.0 by vim's `\<` and `\>`.
- `unicode_to_lower(cp)` — used by re2/pcre's `(?i)` Unicode
  case-fold for multi-byte literals, and since 1.3.0 by pcre's
  backreferences under `(?i)`; with `unicode_to_upper(cp)` by re2's
  brackets.
- `unicode_canonical_decomp(cp, buf, cap)` and `_uc_canonical_reorder`
  — used by fuzzy's `FUZZY_FLAG_UNICODE_NFD` (since 1.2.1; it called
  `str_normalize(s, NFD)` before, and its output is byte-identical).
- `_uc_decode_utf8(src, off, src_len, cp_out)` — used by the re2 / pcre /
  vim matchers and fuzzy's NFD for codepoint extraction. Strict since 1.2.3
  (cyrius 6.7.23): an overlong form, a surrogate and a value past U+10FFFF are one
  U+FFFD and one step a byte, and a character cut short is one for all of
  its bytes.

Consumers must include `lib/unicode/categories.cyr`,
`lib/unicode/casefold.cyr` and `lib/unicode/normalize.cyr` (transitively
including `_decode.cyr`) alongside niyama, plus `lib/alloc.cyr` and
`lib/string.cyr`. `dist/niyama.deps` lists the leaves, and since v1.0.13
the bundle's own requires block includes them. `lib/str.cyr` is no longer
needed since 1.2.1.

### From `src/posix_classes.cyr` (niyama-internal shared)

- `_posix_match_class_name(pat, pos, pat_len)` — recognizes
  `[:name:]` keywords for the 12 POSIX bracket classes. Used by all
  four regex engines.
- `_posix_apply_filler(class_base, ci, category)` — fills the
  byte-bitmap for a recognized POSIX class.

### From `src/unicode_props.cyr` (niyama-internal shared)

- `_uprops_parse_class(pat, pos, pat_len)` — recognizes `\p{NAME}`
  / `\P{NAME}` short names; returns 30-bit GeneralCategory mask.
- `_uprops_test(cp, mask)` — runtime category-membership test.

These two niyama-internal modules are part of `dist/niyama.cyr`'s
single-include bundle.

## Engine-selection guidance

See [`docs/development/state.md` § Engine-selection guidance for
consumers](../development/state.md#engine-selection-guidance-for-consumers)
for the consumer-facing flavor-picking rubric.

## Versioning post-v1.0

Per ADR 0010 § Post-freeze evolution model:

- **niyama v1.x patches** — bug fixes only. No surface changes. (1.2.6 is
  an exception, with an ADR: 0015.)
- **niyama v1.x minors** — what a consumer needs beyond that, each with an
  ADR; 1.3.0 changes answers (ADR 0016).
- **Post-fold via cyrius stdlib** `lib/niyama.cyr` — additive
  extensions only. New error codes at next-available numeric slot,
  new opcodes at next index, new API as pure additions.
- **niyama v2.0** — hypothetical; for non-additive changes that
  exceed the post-fold model. Would be a new namespace; v1.x
  consumers are not affected.
