# Submit a marketing asset for review

Source: https://docs.shipeasy.ai/api/operations/submitTrailMarketingAsset

> >-

Move a draft to `in_review`, where a person approves it or asks for changes. On a trail whose autopilot is on with `limits.marketing.approve`, a draft inside those limits is approved at once as `autopilot (authorized by <email>)` and goes out at its timing; one outside them waits for a person.

Served only while the `trail_marketing` flag is on for the project; otherwise `404`.

Safe for the restricted ops key.

**Use case:** The agent finished the launch email; hand it to the trail's lead.
