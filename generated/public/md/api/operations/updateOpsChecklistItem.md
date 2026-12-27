# Update a checklist line

Source: https://docs.shipeasy.ai/api/operations/updateOpsChecklistItem

> >-

Change one checklist line: its `text`, its `position`, or its `status`.
The dev ticks a line `done` (or back to `open`); QA marks a `done` line
`verified`, or `returned` with a `note` saying what is still wrong; ticking
a returned line `done` again clears the note and hands it back to QA. Who
did what is recorded from the caller's identity, or `agent` when given. An
illegal move (verifying an `open` line) answers 409 `INVALID_TRANSITION`.

**Use case:** QA retests a feature, verifies three lines and returns the
fourth: "the export still drops the header row".
