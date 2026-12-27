# List an item's checklist

Source: https://docs.shipeasy.ai/api/operations/listOpsChecklist

> >-

The to-do checklist inside a queue item, in display order (archived lines
left out, max 200). Each line is `open`, `done` (the dev ticked it),
`verified` (QA confirmed it) or `returned` (QA sent it back — `note` says
why). `ops get` returns the same list as `checklist`.

**Use case:** A coding agent picks an item up and works its `returned`
lines first, then the `open` ones.
