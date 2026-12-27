# Preview a marketing asset

Source: https://docs.shipeasy.ai/api/operations/previewTrailMarketingAsset

> >-

The asset as it will go out: the rendered email or post with every link UTM-tagged, and for an email the recipient count after the suppression list and today's cap.

Served only while the `trail_marketing` flag is on for the project; otherwise `404`.

Safe for the restricted ops key.

**Use case:** Before approving, check the email reaches the members it should and fits today's cap.
