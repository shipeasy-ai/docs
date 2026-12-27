# Get a media generation

Source: https://docs.shipeasy.ai/api/operations/getTrailMarketingGeneration

> >-

One generation, brought up to date with the generator first: this read is what notices that it finished and copies the file into the trail's media. Poll it — every few seconds for an image, every half minute for a video — until `status` is `completed`, `failed`, `nsfw` or `canceled`.

Served only while the `trail_marketing` flag is on for the project; otherwise `404`.

Safe for the restricted ops key.

**Use case:** Wait for the video, then put its `media.url` on the post.
