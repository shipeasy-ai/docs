# Search the project brain

Source: https://docs.shipeasy.ai/api/operations/searchBrainNotes

> >-

Call this when you need what the team knows about a topic: "what did we
decide about X", "why is it done this way". Returns conventions, pitfalls,
decisions (chosen, rejected, why), concepts and facts, each with the line
that matched. Starting work? Read `ops brain brief` first.

It searches titles, slugs, tags, summaries, bodies and current fact
values, across the knowledge notes and the note every item, trail, flag,
metric, PR and file has. A title, slug or tag hit ranks over a body hit,
knowledge over the entity notes it hangs on, and a well-linked note over
a lonely one. No `q` returns the most recently updated notes. A decision
row carries `decision` (chosen, rejected, why, by); read any note in full
with `ops brain get <slug>`.

A `stub` (a name something links to, nothing written yet) and a `merged`
note are left out unless `status` asks for them. An empty answer is
recorded as a gap the team sees, so search for what you actually need.

**Use case:** "What did we decide about checkout retries?" →
`ops brain search "checkout retry" --type decision`.
