# List contact lists

Source: https://docs.shipeasy.ai/api/operations/listMarketingLists

> >-

The project's uploaded contact lists, newest first, with their size and consent attestation. Archived lists are included with `archivedAt` set.

Served only while the `trail_marketing` flag is on for the project; otherwise `404`.

Safe for the restricted ops key.

**Use case:** Pick the attested list to send the launch email to.
