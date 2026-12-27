# Teach the brain what the work taught

Source: https://docs.shipeasy.ai/api/operations/ingestBrain

> >-

Call this before you close out work that taught something a later run
needs — a pitfall, a convention, how a component fits, where the code
lives — and when seeding the brain from the repo. Sends one to twenty
notes. For a call between alternatives, use `ops brain decide`.

Each note is reconciled into the note its title lands on rather than
added beside it: the later claim wins within the same source strength, a
weaker source never overwrites a stronger one (a person > verified code >
a merged PR > a ticket > text sent in), every rewrite keeps a revision,
and the same text twice changes nothing.

By default shipeasy's model extracts and verifies the text (billed to the
project's Jarvis credits). When you already wrote each note in its final
form — seeding from the repo — pass `extract: false` and use the markup:
`type:: convention`, `summary:: one line`, `key:: value` facts, typed
links (`depends_on:: [[Billing]]`), `[[Other note]]`, `@gate:<key>`, `#42`,
backticked repo paths. Ground each note with `evidence` — a repo path and
a snippet copied verbatim from it; verified evidence makes the note
outrank anything said about that code, and it is re-checked when the file
changes. Tag a note with the project's own tags: `tags:: checkout, ios`
(see `tags list`). Only tags the project already has are kept; any other
comes back in `dropped`. Lessons, not logs: one subject per note.

A decision can be written in the markup too: under `type:: decision`, the
lines `chosen::`, `question::`, `why::` and `by::` and one
`rejected:: <label> — <why>` line per alternative turned down fill the
note's decision record (`decided_by:: <name>` reads as `by`). One
decision made right now is simpler as `ops brain decide`.

**Use case:** Seeding: read README / CLAUDE.md / design docs, then send
`{notes: [{text: "# Retries are capped\ntype:: convention\n…", extract: false, source: "seed:claude", evidence: [{path: "src/retry.ts", snippet: "export const MAX_RETRIES = 3;"}]}]}`.
