# Mark a fired alert as noise

Source: https://docs.shipeasy.ai/api/operations/markAlertNoise

> >-

Waves a fired alert off as **noise** — it closes as `dismissed` (the queue item goes `wont_fix`) and is recorded as noise rather than a plain dismissal — and optionally relaxes the rule that raised it so the same condition fires less often.

- **No `relax`** — mark as noise only; the rule is untouched.
- **`relax: "recommended"`** — apply the recommended suggestion from `GET /api/admin/alerts/{id}/relax-options`.
- **`relax: "<field>"`** (`threshold`, `rangeMin`, `rangeMax`, `sigma`, `requiredBuckets`, `windowHours`, `noDataMinutes`) without `value` — apply the computed suggestion for that field. `422` when the backtest has none for it, with the reason.
- **`relax: "<field>"` with `value`** — set that field to exactly `value`. It must be a relaxation (a higher `gt` threshold, a lower `lt` one, a wider range, a higher sigma, more required buckets, a longer window); a value that would make the rule fire more is refused with `422` — tighten a rule with `PATCH /api/admin/alert-rules/{id}`. Warning / recovery levels move by the same delta; a longer window pins the bucket width and keeps an "N of M" rule's ratio.

The rule change goes through the alert-rule update, so it is validated, audited, and restorable exactly like any other edit. The ops item records it as `context.alert.noise` — `{ by, at, relaxed: { field, dimension, from, to } | null }`. Returns the closed alert and the relaxation applied (or `null`).
