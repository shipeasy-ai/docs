# Archive a trail's marketing media

Source: https://docs.shipeasy.ai/api/operations/archiveTrailMarketingMedia

> >-

Take a media file down: its public link answers `404` from then on and the file is removed. Refused with `409` while an asset that has not gone out yet (a draft, one in review, an approved or scheduled one) still carries the link — edit the asset first. An asset already delivered does not block it: taking a file down after the fact is the owner's call, and the post that carried it will show a broken image.

Served only while the `trail_marketing` flag is on for the project; otherwise `404`.

Not open to the restricted ops key.

**Use case:** The wrong screenshot was uploaded and it shows a customer's name; take it down.
