# Suggest how to relax a noisy alert's rule

Source: https://docs.shipeasy.ai/api/operations/getAlertRelaxOptions

> >-

Computes, for one fired `metric_rule` alert, the smallest change to its rule that would have kept THIS firing quiet — one suggestion per dimension the rule can be relaxed on:

- **value** — the bound itself: `threshold`, a range edge (`rangeMin` / `rangeMax`), or `sigma` for anomaly / outlier rules. A warning or recovery level moves by the same delta, so their ordering survives.
- **buckets** — `requiredBuckets`, on a rule that already counts "N of M" breaching buckets.
- **time** — `windowHours` (or `noDataMinutes` for a no-data rule). The bucket width is pinned at its current size, so the window grows by buckets rather than widening them.

No model is involved. The suggestions come from a **backtest**: the rule is replayed over the metric's recent data (up to 7 days plus the firing) with the evaluator's own arithmetic and raise/clear state machine, and each knob is searched for the smallest value whose replay never has this alert open, plus a little headroom, rounded to a number a person would type. Each option reports how often the rule fired over the replayed span before and after the change. The `recommended` option is the one that gives up the fewest OTHER firings (ties go to the smaller change).

Read-only — nothing changes. Apply a suggestion with `POST /api/admin/alerts/{id}/noise`.

**Use case:** before marking an alert as noise, see what it would take for the rule to stop raising it, and what that costs in coverage.
