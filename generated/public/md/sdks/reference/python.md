# Shipeasy Python SDK — Overview

Source: https://docs.shipeasy.ai/sdks/reference/python

> shipeasy is the server SDK for Shipeasy — feature flags, remote configs, killswitches, and metric tracking. It uses your server key and…

> **Note**
Generated from the SDK's own `/docs/` — also served raw at [`https://shipeasy-ai.github.io/sdk-python/pages/overview.md`](https://shipeasy-ai.github.io/sdk-python/pages/overview.md).

`shipeasy` is the **server** SDK for Shipeasy — feature flags, remote configs,
killswitches, and metric tracking. It uses your **server key**
and must never be embedded in a browser.

## Mental model: `configure()` once, then `Client(user)` per request

There are exactly two things to learn:

1. **`configure()`** — call it **once** at process start with your server key and
   an optional `attributes` transform (your user object → the Shipeasy attribute
   map). This is the whole setup story.
2. **`shipeasy.Client(user)`** — construct a cheap, **user-bound** handle per
   request and read with **no user argument** (the user is bound at construction).

```python
import shipeasy

shipeasy.configure(
    api_key="sdk_server_...",
    attributes=lambda u: {"user_id": u.id, "country": u.country, "plan": u.plan},
)

# construct once per callsite (cheap; binds the user)
client = shipeasy.Client(current_user)

if client.get_flag("new_checkout"):
    ...
config = client.get_config("billing_copy")
client.track("purchase", {"amount": 49})  # on conversion
```

## Modules

The package is one core plus six modules (flags, experiments, events, errors,
i18n, bug reports). `import shipeasy` loads them all and `shipeasy.configure()`
starts them all; import `shipeasy.core` plus the ones you use and list them in
`configure(..., modules=[flags, errors])` to load nothing else. See
[modules](https://github.com/shipeasy-ai/sdk-python/blob/main/docs/pages/modules.md).

## What the bound `Client` does

Everything you need per request is on `Client(user)` — no user argument on any
call:

- `get_flag(name, default=False)` · `get_flag_detail(name)`
- `get_config(name, decode=None, default=None)`
- `get_killswitch(name, switch_key=None)`
- `track(event, properties=None)`

Constructing a `Client(user)`
before `configure()` raises `RuntimeError`.

## The configure family

| call | when |
| --- | --- |
| [`configure(api_key=...)`](https://docs.shipeasy.ai/sdks/reference/python/configuration) | production — your server key |
| [`configure_for_testing(...)`](https://docs.shipeasy.ai/sdks/reference/python/testing) | unit tests — no network, seed overrides |
| [`configure_for_offline(...)`](https://docs.shipeasy.ai/sdks/reference/python/testing) | evaluate real rules from a snapshot / file |

After any of them, you read the same way: `shipeasy.Client(user)`.

## Feature pages

- [installation](https://docs.shipeasy.ai/sdks/reference/python/installation) — `pip install shipeasy`, frameworks, `configure()`
- [configuration](https://docs.shipeasy.ai/sdks/reference/python/configuration) — `configure()`, keys, `attributes`, one-shot vs poll, options
- [modules](https://github.com/shipeasy-ai/sdk-python/blob/main/docs/pages/modules.md) — load only what you use: `shipeasy.core` + `modules=[...]`
- [flags](https://docs.shipeasy.ai/sdks/reference/python/flags) — `get_flag`, `get_flag_detail`, defaults
- [configs](https://docs.shipeasy.ai/sdks/reference/python/configs) — `get_config`, typed decode, defaults
- [killswitches](https://docs.shipeasy.ai/sdks/reference/python/killswitches) — `get_killswitch`
- [error-reporting](https://docs.shipeasy.ai/sdks/reference/python/error-reporting) — `see()` structured reporting
- [bug and feature reports](https://docs.shipeasy.ai/sdks/reference/python/bug-reports) — file tickets from your app, `scope` for one customer
- [testing](https://docs.shipeasy.ai/sdks/reference/python/testing) — `configure_for_testing`, `configure_for_offline`, overrides
- [openfeature](https://docs.shipeasy.ai/sdks/reference/python/openfeature) — `ShipeasyProvider`
- [advanced](https://docs.shipeasy.ai/sdks/reference/python/advanced) — anon-id middleware, private attrs, sticky bucketing, manual exposure, SSR
