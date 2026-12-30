# 006 — A pcre group is set when it closes, not when it opens

`\1` inside group 1 is the text that the group had the round before. A `SAVE` writes the group's start when the group
opens, so the pair in the save table is torn while the group is open: the new start, and the end of the round before.
pcre is the only engine that can ask for a group then.

## What's true

- **PCRE2 sets both ends at once, when the group closes.** While it is open, `\1`, `(?(1)…)` and the answer all see the
  round before, or no group at all in the first round.
- **niyama does the same where it can be seen** (1.3.0). `_pcre_link_open_refs` looks at the finished program. A group
  that can be asked for while it is open gets a slot of its own among the loop slots: its opening `SAVE` writes that slot,
  and a `_PCRE_OP_CLOSE` stands where its end was, which sets start and end together.
- **Two kinds of group can be asked for while they are open:** one with its own `\N` inside, as the text of the pattern
  has it, and in a program with a recursion each group that a `\N` names, because `(?P>name)` can be called from inside it.
- **Every other group keeps its two `SAVE`s,** and its cost. No backreference meets it open.
- **A condition reads the end.** `(?(1)…)` asks for `save[3]`. The end is written at the close in both shapes, so a
  condition needs no slot.
- **The slot is trailed as every save is.** Backtracking restores it, a recursion gives it back, and a lookaround puts the
  loop slots back to what they were at its entry. No new rule was needed for any of them.

## What breaks it

- Running `_pcre_link_open_refs` before `_pcre_link_calls`, which finds a group's body by its two `SAVE`s.
- Any pass that moves instructions after it: it writes slots, not pcs, but it is written for the finished program.
- Reading a group's start where its end is meant. Until 1.2.6 the condition did, and `(a(?(1)b|c))` matched `ab`.

## The numbers

60,000 patterns full of groups that name themselves, ten subjects each, against PCRE2 10.50: 5,843 had another answer in
1.2.6, and 100 have now. Of the 100, 40 go away when PCRE2 is asked without its start optimization, which takes a match for
too short there (Perl agrees with niyama). The rest is a loop `X+` whose first round takes nothing and whose second
would take something only because the first set the group, `((?(1)a|c)*)+`: PCRE2 stops after the first, niyama goes round
once more ([ADR 0012](../adr/0012-pcre-explicit-backtrack-stack.md) § Empty iterations).
