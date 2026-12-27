# Draft a marketing asset

Source: https://docs.shipeasy.ai/api/operations/createTrailMarketingAsset

> >-

Draft an email, post or ad for one of the trail's marketing channels. The channel decides the kind: `email` makes an email, `ads` an ad, every other channel a post. The draft goes nowhere until it is submitted and approved: by a person, or by autopilot on a trail where a person turned marketing approval on.

Served only while the `trail_marketing` flag is on for the project; otherwise `404`.

Safe for the restricted ops key.

**Use case:** An agent drafts the launch email for the trail's members from the plan's marketing block.
