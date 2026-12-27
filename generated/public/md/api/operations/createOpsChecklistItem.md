# Add a checklist line

Source: https://docs.shipeasy.ai/api/operations/createOpsChecklistItem

> >-

Add one line to the end of a queue item's checklist, `open`. Write a
multi-part plan as one line per part, so the dev can tick each off and QA
can verify or return each on its own. The author is the caller's identity;
pass `agent` to record the line as added by that agent type. An item holds
at most 200 lines.

**Use case:** An agent starting a feature lists the four changes it will
make, then ticks them off as they land.
