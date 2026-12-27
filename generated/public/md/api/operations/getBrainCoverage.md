# Check how complete the brain is on a topic

Source: https://docs.shipeasy.ai/api/operations/getBrainCoverage

> >-

Call this when asked whether the brain is complete on a topic, or to
fill its gaps. Returns the notes in scope, a 0-100 `score`, and `gaps`
worst first; `next` is the worklist of what to write.

It takes the notes matching `topic` (or `slug` and its neighbours), then
checks them for gaps: subjects other notes link to that nobody wrote,
thin notes, notes with no summary, notes that name code but are not
grounded in it, anchors whose code changed, held claims, live
contradictions, notes untouched for six months, and the kinds of
knowledge still missing (no pitfall, no decision…).

**Use case:** a system keeps the brain complete on what matters. It reads
`ops brain coverage --topic checkout`, ingests notes that answer `next`,
and reads coverage again until the score stops moving.
