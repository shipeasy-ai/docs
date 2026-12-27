# Read a neighbourhood of the brain

Source: https://docs.shipeasy.ai/api/operations/getBrainGraph

> >-

Call this to see everything around one note — the work, files, flags
and knowledge it connects. Returns the notes within `depth` hops of
`slug` (links followed both ways) and the edges between them — or,
without a slug, the most recently updated notes and their edges.

**Use case:** Everything two hops from `item/42`: its files, the flags it
mentions, and the pitfalls other work left on them.
