# List the social accounts a post can be published on

Source: https://docs.shipeasy.ai/api/operations/listMarketingPublisherAccounts

> >-

The accounts the project's connected publisher reaches, read from Zernio on each call. Put an account's `target` in a post's `content.target` and the post is published there when it is delivered, instead of being handed to a person. An account that is not `postable` is listed with why.

Served only while the `trail_marketing` flag is on for the project; otherwise `404`. `409 PUBLISHER_NOT_CONNECTED` when no key is connected or Zernio no longer accepts it.

Safe for the restricted ops key.

**Use case:** The drafting agent picks the project's LinkedIn page as the target of the launch post.
