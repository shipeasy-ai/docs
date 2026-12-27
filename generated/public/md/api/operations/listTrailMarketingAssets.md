# List a trail's marketing assets

Source: https://docs.shipeasy.ai/api/operations/listTrailMarketingAssets

> >-

Every email, post and ad drafted on the trail, oldest first, with its state, its approval, its delivery evidence (sent / suppressed / failed counts, or the post or campaign URL) and whether its timing would let it go out now.

Served only while the `trail_marketing` flag is on for the project; otherwise `404`.

Safe for the restricted ops key.

**Use case:** Before the release, check which announcements are still waiting on a person's approval.
