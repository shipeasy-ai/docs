# Read one brain note

Source: https://docs.shipeasy.ai/api/operations/getBrainNote

> >-

Call this to open a note a brief, a search or a `[[slug]]` line in your
prompt named, before you act on its headline. Returns it in full: body,
current facts and their history, a decision's record (what was chosen,
each alternative and why) and every link in and out.

Also: held claims, every source that asserted it, `decides` (the item or
trail a decision was made on) and `supersededBy` (a later note replaced
this one — read that instead). A backlink reads by its inverse relation
(`touched_by`, `superseded_by`).

**Use case:** `ops brain get flag/checkout` shows every item, trail,
decision and pitfall that mentions the flag.
