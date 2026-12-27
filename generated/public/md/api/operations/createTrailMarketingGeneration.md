# Generate an image or a video for a trail

Source: https://docs.shipeasy.ai/api/operations/createTrailMarketingGeneration

> >-

Ask the project's connected media generator (Higgsfield) for an image or a video. It answers at once with the request `queued`; read it again (`trails marketing-media generation`) until its `status` is final — an image takes seconds, a video minutes. A `completed` generation's file is in the trail's media and its `media.url` goes in a post's or an ad's `media`, or in an email's HTML.

The cost is the project's own: the generator bills the key a person connected. Before anything is made the generator's estimate is checked against the limits that person set — `422` `SPEND_LIMIT` when one generation would cost more than allowed, `429` `SPEND_LIMIT` when the day's limit would be passed, `429` `PLAN_LIMIT` when the plan's generations for the day are used. `409` `GENERATOR_NOT_CONNECTED` when no key is connected, `409` `GENERATOR_BALANCE` when the balance there is too low. A request the generator fails or moderates is not charged and does not count against the day; one that fails after the generator made the file does.

Asking again for exactly what you already have in flight on the trail (same model and input, within ten minutes) answers with that request instead of buying a second — safe to retry after a timeout. Once it has finished, the same ask makes a new one. `422` `VALIDATION` when the trail's media, with what is still being made, already fill it.

Served only while the `trail_marketing` flag is on for the project; otherwise `404`.

Safe for the restricted ops key.

**Use case:** The drafting agent uploaded a screenshot of the new export dialog; it asks for a six-second video that starts from it, for the launch post.
