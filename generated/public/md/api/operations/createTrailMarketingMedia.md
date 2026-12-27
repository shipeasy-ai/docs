# Add an image or a video to a trail

Source: https://docs.shipeasy.ai/api/operations/createTrailMarketingMedia

> >-

Add an image or a video the trail's marketing can carry. Send the bytes as `contentBase64` (a bare base64 string or a `data:` URI) or give a public https `url` for the server to fetch — exactly one of the two. Up to 25 MiB; PNG, JPEG, WebP, GIF, MP4, WebM or QuickTime (`415` otherwise). A trail holds at most 200 media that are not archived (`422` beyond; archive one first).

The response carries a public `url`: anyone holding it can fetch the file, which is what lets a social platform, Slack or an email client show it. Put it in a post's or an ad's `media`, or reference it from an email's HTML. Nothing lists these links, and each is unguessable.

Served only while the `trail_marketing` flag is on for the project; otherwise `404`.

Safe for the restricted ops key.

**Use case:** The drafting agent uploads the product screenshot it captured, then writes the post that carries it.
