# Mark a marketing asset delivered

Source: https://docs.shipeasy.ai/api/operations/markTrailMarketingDelivered

> >-

Record that a handed-off post or ad went out, with its URL: `postUrl` for a post, `campaignUrl` plus the `budget` actually set for an ad. Only an asset that is `delivering` — ready to post, its timing has arrived — can be marked. Emails are marked delivered by the send itself.

Recording a hand-off is a person's call — only a dashboard session or a device-auth CLI session can do it.

Served only while the `trail_marketing` flag is on for the project; otherwise `404`.

Not open to the restricted ops key.

**Use case:** The lead posted the announcement on LinkedIn; record the post's URL.
