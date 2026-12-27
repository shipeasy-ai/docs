# List tracked errors

Source: https://docs.shipeasy.ai/api/operations/listErrors

> >-

Returns a single page of tracked production errors as a **bare JSON array** (no pagination envelope), ordered by `lastSeenAt desc`. Only `open` errors are returned unless `status` says otherwise. Filter with `status`, free-text-search with `q`, and cap the page with `limit`.

Tracked errors are never filed by hand — an ingestion path (worker log drain / the `see()` SDK reporter) folds each occurrence into a row keyed by `fingerprint`, bumping `count` and `lastSeenAt`. This surface only reads them and (via PATCH) flips their `status`.

Occurrences are rolled up into stored rows on a schedule (twice an hour), and this list adds everything reported since the last roll-up, so a new error shows up within seconds of being reported. Stored rows get their `count`, `lastSeenAt`, and a missing `causedByFingerprint` brought up to date. An error reported for the first time and not yet rolled up is listed with id `ae:<fingerprint>`; it is always `open`, so it appears only when `status` is `open` or `all`. Pass that id to `GET /api/admin/errors/{id}` like any other.

**Use case:** Snapshot the project's open issues for a triage dashboard, or drive a CI gate that fails the build when any `open` error of `kind: uncaught` exists in `prod`.
