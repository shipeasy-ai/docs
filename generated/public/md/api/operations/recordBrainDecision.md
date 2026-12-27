# Record a decision the moment it is made

Source: https://docs.shipeasy.ai/api/operations/recordBrainDecision

> >-

Call this the moment a person makes a call between alternatives in your
session, including their answer to a question you asked them: what was
chosen, over what, and why. Not for an answered `ops questions ask`
question (it records itself), a routing answer or "no preference".

A decision is the one thing the code cannot show: what was turned down,
and why. Record it once and every later run that touches the same item,
files or topic is handed it in its brief instead of re-opening the
question. Give `title` (the decision in one line), `chosen`, the
`rejected` alternatives with the reason each lost, `why`, and `by` when a
person decided. Tie it to the work with `item` or `trail`, and to what it
concerns with `about` (a flag, a repo path, a concept).

The same `title` again updates that decision instead of adding a second
one, and `slug` names an existing decision to update in place; either way
a field left out keeps its value, so adding a reason later is one small
call. `supersedes` marks the earlier decisions this one replaces. An
agent's record never overwrites what a person recorded in the dashboard:
the answer is then `unchanged`, with the record that stands.

**Use case:** the user says "cap capture retries at 3, a fourth lands
after the idempotency key expires" →
`ops brain decide "Capture retries stop at 3" --chosen "Retry 3 times with backoff" --rejected "Retry until success" --rejected "No retry" --why "A fourth retry lands after the idempotency key expires" --item 42`.
