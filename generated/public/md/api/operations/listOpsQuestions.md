# List an item's questions

Source: https://docs.shipeasy.ai/api/operations/listOpsQuestions

> >-

The structured questions asked on a queue item, with their answers —
newest first (max 100). Pull this to read the answers to questions you
asked: an answered question reads `status: completed` and carries
`answer.selected` (the option labels picked) and `answer.other` (the
free-text "Other" reply, or `null`). `answer.selected` of exactly
`["No preference"]` means the person has no opinion: pick the simplest
option that changes the least, and don't overcomplicate it. An option
with `action` set is a platform action answer: when it was picked, the
platform already carried it out (`deliveredAt`, or `deliveryError` when it
failed) — the item was closed, sent to QA, handed to a person, … — so
there is nothing left for you to do on it.

**Use case:** You asked with `delivery: poll` from a live session — poll
this until your questions read `completed`, then continue with the answers.
