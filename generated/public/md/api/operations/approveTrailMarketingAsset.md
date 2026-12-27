# Approve a marketing asset

Source: https://docs.shipeasy.ai/api/operations/approveTrailMarketingAsset

> >-

Approve an asset in review. Every link in its body is tagged with `utm_source`, `utm_medium`, `utm_campaign=trail-<n>` and `utm_content=<asset id>`, so signups are credited to it. An email whose audience does not fit what is left of today's cap is refused (`409`).

Through this endpoint, approving is a person's call. Only a dashboard session or a device-auth CLI session can approve — ops keys, project admin keys and agents are refused with `403`. This operation is not exposed as an MCP tool. Autopilot approves a draft only on a trail where a person turned marketing approval on (`autopilot.limits.marketing.approve`), never through this endpoint: it acts when the draft is submitted, and the asset's `approvedBy` then reads `autopilot (authorized by <email>)`.

Served only while the `trail_marketing` flag is on for the project; otherwise `404`.

Not open to the restricted ops key.

**Use case:** The trail's lead read the preview and approves the launch email.
