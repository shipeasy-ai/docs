# Ask the team questions about an item

Source: https://docs.shipeasy.ai/api/operations/askOpsQuestions

> >-

Ask 1–4 structured questions about a queue item — the way to get a
decision from a person when the implementation needs one. Each question
is the `AskUserQuestion` shape: a short `header` chip, the full
`question`, 2–4 `options` (`label` + `description`), and `multiSelect`
(checkboxes instead of radios). The person can always answer "Other" in
free text, or "No preference" (leave the call to you — take the simplest,
least-change option), so never add an "Other" or a "No preference"
option yourself. The questions render
at the very top of the item's detail panel and mark the row in the queue.

**Platform action answers.** `actions` offers ready-made answers the
platform carries out itself when picked — `resolve`, `wont_fix`,
`send_to_qa`, `block`, `backlog`, `return_to_queue`, `take_over` (see
`OpsQuestionAction`). They render after your own options with the
platform's labels, and picking one settles the item without re-firing
you: no run is spent on "close it" or "send it to QA". Offer them when an
answer would end your work on the item; a question may be all actions
(2+ of them, no options of your own). Items only, not trails.

**For one customer only.** An item with a `scope` was filed for one user
or account. When what it asks for reads as specific to them, offer
`limit_to_scope` next to your own "for everyone" option before you build.
Picking it creates (or reuses) that scope's feature flag, limits it to the
scope and ties it to the item. The answer then comes back to you like any
other: read `scope.flag` and build the whole change behind it.

**Delivery.** `resume` re-fires your trigger-connector run on the item
once every question it asked is answered, continuing the same run record
with the answers in the prompt — stop after asking. `poll` fires nothing;
poll `GET .../questions` instead. Omitted, it is `resume` when `runId`
names a run launched through a trigger connector, else `poll`.

**On a trail.** Pass the trail handle (`T-12`) as `handle` and the plan
run's id as `runId`: a plan run asks how the trail should ship this way,
and a `resume` answer re-fires the same plan run with the answers in its
prompt. The questions render in the trail page's Plan section.

**Use case:** Blocked on a product decision (which behaviour to keep,
which of two fixes to ship) — ask instead of guessing, then wait for the
answer.
