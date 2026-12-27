# Read each delivered asset's results

Source: https://docs.shipeasy.ai/api/operations/listTrailMarketingResults

> >-

The result of every delivered marketing asset on the trail: its delivery evidence (sent / suppressed / failed counts, or the post or campaign URL), the signups attributed to it (the trail's `trail_marketing_attributed_signups` metric filtered by `utm_content=<asset id>`, since delivery), and how the trail's goal metric moved in the window after delivery against the same window before it.

An asset with no delivery yet is left out. `signups` is `null` when the trail does not measure attributed signups or the read failed; `goal` is `null` when the trail has no goal metric.

Served only while the `trail_marketing` flag is on for the project; otherwise `404`.

Safe for the restricted ops key.

**Use case:** After the launch, see which email or post brought signups and whether the goal moved after it went out.
