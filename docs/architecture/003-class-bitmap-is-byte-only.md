# 003 — Char-class bitmaps are 32 bytes; cover bytes 0–255 only

niyama's character-class storage is a fixed 32-byte bitmap per
class. This is intentional and Unicode-aware features are layered
on top via a separate mechanism (`UPROP`/`NUPROP` opcodes).

## What's true

- Each char class compiles to a **32-byte bitmap** (256 bits, one
  per byte value 0–255).
- Bit `c` of byte `c >> 3` set means the class includes byte `c`.
- Per-engine table: `_<engine>_class_base + class_index * 32`.
- **`MAX_CLASSES = 64`** uniformly across bre/re2/pcre/vim. A
  pattern with 65+ distinct char classes errors with `*_E_TOO_LARGE`.
- Class membership testing at match time reads one byte from input
  and one bit from the bitmap. O(1).

## Why bytes (not codepoints)

Codepoint-indexed bitmaps would be 0x110000 bits (~140 KB) per
class — far too large for a stack-bounded engine. Range-based
storage (sorted intervals) was considered and rejected: the O(1)
lookup cost is load-bearing for `re2_search_class`-style hot paths
(it's already the highest per-iteration cost in the v0.8.0 bench
floor).

**A bracket with characters past ASCII** has both since 1.3.0, in re2 and
vim: the bitmap for its ASCII part, and for the rest a sorted list of
ranges behind the program, 8 bytes each, looked for by halving
(`_nfa_rng_add`, `_nfa_rng_has`). It has an opcode of its own
(`UCLASS` / `NUCLASS`), so a bracket without such a character is tested
as it was. A pattern can have 4,096 ranges.

Patterns that need codepoint-level matching (`\p{L}` etc.) bypass
this bitmap entirely and use the `UPROP` / `NUPROP` opcodes
introduced in v0.8.0, which call `unicode_category()` from the
stdlib at match time. No per-class bitmap, no compile-time
infrastructure cost.

## Consequences

- **`[α-ω]`** cannot be expressed via the bitmap; the codepoints
  don't fit.
  - **In re2/vim** (codepoint-stepped) it is a range of characters
    since 1.3.0. Before, the bytes of α and ω were its members, and
    the test was on the first byte of a character: `[é]` took `ã`.
  - **In pcre and bre** (byte-stepped) it is still the bytes, as in
    PCRE2 without its UTF option; pcre's `\p{...}` is the way to
    codepoint ranges.
- **POSIX bracket classes `[[:alpha:]]`** — these *are* ASCII-only
  by POSIX definition (matched by the implementation in
  `src/posix_classes.cyr`), so the byte bitmap is the correct
  storage. No issue.
- **`\d`, `\w`, `\s`** — all ASCII-only in niyama through v1.0.
  Stored in the bitmap. Consumers wanting Unicode digits/words
  use `\p{Nd}` / `\p{L}`.

## Frozen at v1.0

The 32-byte bitmap and `MAX_CLASSES = 64` are part of the public
ABI. Patterns hitting either limit error cleanly via
`*_E_TOO_LARGE`. v0.9.0 boundary tests (per-engine) lock this
contract.

## What changed when

- M1 (bre) — established 32-byte bitmap, MAX_CLASSES = 64.
- M2-M4 — re2/pcre/vim adopted unchanged.
- v0.7.0 — `src/posix_classes.cyr` extracted the 12 POSIX class
  fillers as a shared module (still byte-bitmap).
- v0.8.0 — `UPROP`/`NUPROP` (and `UCHAR`/`UCHAR_CI`) opcodes
  bypass the bitmap entirely for codepoint-aware matching.
- v0.9.0 — re2 wired into `posix_classes.cyr` (was missed in
  v0.7.0 carve, fixed in v0.9.0 P(-1) review).
- v1.0 freeze — locks layout + limits.
- 1.3.0 — ranges of characters beside the bitmap in re2 and vim.
