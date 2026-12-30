# Answer a question

Source: https://docs.shipeasy.ai/api/operations/answerOpsQuestion

> >-

Answer one open question on a queue item — pick option labels in
`selected` (exactly one unless the question is `multiSelect`) and/or
write a free-text `other`. The question moves to `completed`. When it was
the last open question of a `resume` run, that agent is re-fired on the
item with every answer. Picking a platform action option (`action` set)
instead carries the action out right away — the asking run closes, its
other open questions are withdrawn, and no agent is re-fired; an `other`
sent with it is posted on the item as a comment. The exception is
`limit_to_scope`: its feature flag is created and tied to the item first
(a failure there refuses the answer, and needs flag write access), then
the answer is delivered like any other. A person's action: never
allow-listed for restricted ops keys.

**Use case:** Unblock an agent from the CLI instead of the dashboard.
