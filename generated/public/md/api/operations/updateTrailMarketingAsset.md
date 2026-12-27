# Edit a marketing asset

Source: https://docs.shipeasy.ai/api/operations/updateTrailMarketingAsset

> >-

Change an asset's content, timing or audience. Editing an approved or scheduled asset drops its approval and sends it back to review; editing one with changes requested makes it a draft again. A delivering, delivered, failed or cancelled asset cannot be edited (`409`).

Served only while the `trail_marketing` flag is on for the project; otherwise `404`.

Safe for the restricted ops key.

**Use case:** Fix a typo in the subject line after review asked for changes.
