# 005 — In a single-pass Pike search, thread order is start order

Since 1.2.0, `niyama_bre_search_at` and `niyama_re2_search_at` run one Pike
pass over the subject instead of an anchored run per start offset
([ADR 0013](../adr/0013-bre-gnu-operators-backrefs-leftmost-longest.md)).
Two things that pass gets right depend on one invariant that the code never
checks.

## What's true

- **Every thread list is sorted by start offset, earliest first.** A thread's
  start is its save slot 0, written by the `SAVE 0` at pc 0. This holds
  because:
  - the seed for position `p` is added after every thread already in the
    list, at the lowest priority;
  - a step adds successors to the next list in the order it walks the
    current one;
  - the dedup (`lastgen[pc] == gen`) only ever drops a later arrival.
- **The dedup therefore never costs a match.** When two threads reach the
  same pc at the same position, the one kept is the earlier start. Both
  have the same future, and the earlier start is the better answer under
  both match rules.
- **Leftmost-first needs nothing extra.** List order is priority order, as
  in the old anchored runs. The first MATCH cuts every thread behind it,
  which includes every later start.
- **Leftmost-longest leans on it too.** When a MATCH is found at index `i`,
  every thread before `i` started no later than it did, so the threads that
  could still beat it are exactly those with an earlier start (a more
  leftmost match) and those with the same start (a longer one). Threads that
  started later are dropped by one comparison against the best start.

## What breaks it

- Seeding anywhere other than the end of the current list (for example,
  seeding before stepping, into the list being stepped).
- Reordering a list, or a dedup that keeps the last arrival.
- **Reusing a generation across a position jump.** The first-byte skip moves
  the position while the list is empty. The marks of the current generation
  were made at the old position, so the skip bumps `gen`. Without that bump,
  a seed at the new position would be wrongly deduped against marks that
  belong to the old one.

## Where it lives

`_bre_pike_exec` (src/bre.cyr), `_re2_pike_exec` (src/re2.cyr) and, since
1.2.1, `_vim_pike_exec` (src/vim.cyr). pcre and bre's backreference matcher
backtrack per start offset and do not depend on it.

vim's threads carry one more word, their **origin**: the offset the attempt
began at. `\zs` rewrites group 0's start in the middle of a match, so the
start slot cannot stand in for it. A search returns the origin, as the
per-offset loop returned the offset it was trying. The ordering argument is
unchanged: origins, not slot 0, are what increase along each list.

The differentials in `fuzz/bre.fcyr`, `fuzz/re2.fcyr` and `fuzz/vim.fcyr`
check the consequence: the single pass must find what an anchored run at each
offset finds (in both match modes for re2, in all four magicness modes for
vim, with codepoint-boundary offsets for re2 and vim).
