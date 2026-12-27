# Deliver a marketing asset now

Source: https://docs.shipeasy.ai/api/operations/deliverTrailMarketingAsset

> >-

Send an approved asset now — if its timing allows. When the timing has arrived it moves to `delivering`: an email goes to the mail queue, a post or ad waits for a person to post it and mark it delivered. When it has not, the asset moves to `scheduled` and goes out on its own once it does. Refused with `409` while the `marketing/pause_sends` kill switch is armed.

Served only while the `trail_marketing` flag is on for the project; otherwise `404`.

Not open to the restricted ops key.

**Use case:** The flag reached 100 % an hour ago; send the announcement now rather than waiting for the next tick.
