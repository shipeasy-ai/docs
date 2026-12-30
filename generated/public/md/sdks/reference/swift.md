# Overview

Source: https://docs.shipeasy.ai/sdks/reference/swift

> Shipeasy is the native client Swift SDK for Shipeasy — feature flags, dynamic configs, killswitches, and i18n for an iOS / macOS / tvOS /…

> **Note**
Generated from the SDK's own `/docs/` — also served raw at [`https://shipeasy-ai.github.io/sdk-swift/pages/overview.md`](https://shipeasy-ai.github.io/sdk-swift/pages/overview.md).

`Shipeasy` is the **native client** Swift SDK for [Shipeasy](https://shipeasy.ai) —
feature flags, dynamic configs, killswitches, and i18n for an
iOS / macOS / tvOS / watchOS app. It uses a **public client key** (`pk_…`, safe
to embed in a shipped app), evaluates one device user server-side over
`POST /sdk/evaluate`, and serves cheap local reads from the cached response.

## Mental model: `configureClient()` once, then `identify` + read

You call `configureClient(clientKey:)` **once** at app launch. It returns a
`ShipeasyClient` and registers it as the process-global one (fetch it later with
`shipeasyClient()`). Then you `identify(...)` the device user (which evaluates and
caches assignments) and read flags/configs from the cache:

```swift
import Shipeasy

// Once, at app launch — PUBLIC client key (pk_…), safe to embed:
let client = configureClient(clientKey: "pk_live_…")

// Bind the user (pass [:] for a logged-out visitor). Awaiting the first identify
// guarantees the first reads see assignments:
await client.identify(["user_id": "u_123", "plan": "pro"])

// Reads serve the cached /sdk/evaluate response (no per-call network):
let enabled = await client.getFlag("new_checkout")
```

`ShipeasyClient` is a Swift `actor`, so its methods are `async` — you `await`
them. Reads are served from a **local cache** of the last `/sdk/evaluate`
response, so they never hit the network and are safe from any thread. Before the
first `identify`, reads return the supplied defaults.

The **persisted device `anonymous_id`** is the whole point of the client SDK: it
survives cold starts so a logged-out visitor buckets identically into every
fractional rollout on every launch. See
[configuration](https://docs.shipeasy.ai/sdks/reference/swift/configuration) and [advanced](https://docs.shipeasy.ai/sdks/reference/swift/advanced#anonymous-id-persistence--anonymousstore).

## The things you use

| Function / type            | Role |
| -------------------------- | ---- |
| `configureClient(...)`     | Called **once** at app launch. Wires the client key, HTTP, and the anon-id store; returns the `ShipeasyClient` and registers it globally. First-config-wins (idempotent). See [configuration](https://docs.shipeasy.ai/sdks/reference/swift/configuration). |
| `shipeasyClient()`         | Fetch the configured client (`ShipeasyClient?`), or `nil` if `configureClient` hasn't run. |
| `client.identify(_:)`      | Bind the device user + refresh assignments over `/sdk/evaluate`. Call at launch, on login, and whenever targeting attributes change. |
| `client.reset()`           | Logout: clear `user_id`, keep the device `anonymous_id`, re-evaluate as anonymous. |
| `client.getFlag/getConfig/getKillswitch` | Cached reads for the current user. |
| `client.track(_:properties:)` | Conversion telemetry (fire-and-forget). |
| `see(_:)` family           | Structured error reporting. See [error-reporting](https://docs.shipeasy.ai/sdks/reference/swift/error-reporting). |

Each feature is its own module — `ShipeasyFlags`, `ShipeasyExperiments`,
`ShipeasyEvents`, `ShipeasyErrors`, `ShipeasyI18n` — on top of `ShipeasyCore`.
Link only the ones you use and list them in
`configureClient(clientKey:modules:)`; the `Shipeasy` product is the full
barrel. See [modules](https://github.com/shipeasy-ai/sdk-swift/blob/main/docs/pages/modules.md).

## Pages

- [installation](https://docs.shipeasy.ai/sdks/reference/swift/installation) — SwiftPM dependency, platforms, where to call `configureClient`, and custom anon-id stores.
- [configuration](https://docs.shipeasy.ai/sdks/reference/swift/configuration) — `configureClient(...)`, every option, the persisted anon-id, `shipeasyClient()`.
- [modules](https://github.com/shipeasy-ai/sdk-swift/blob/main/docs/pages/modules.md) — link only what you use: `ShipeasyCore` + module products, `configureClient(modules:)`.
- [flags](https://docs.shipeasy.ai/sdks/reference/swift/flags) — `getFlag`, defaults.
- [configs](https://docs.shipeasy.ai/sdks/reference/swift/configs) — `getConfig`, defaults, typed reads.
- [killswitches](https://docs.shipeasy.ai/sdks/reference/swift/killswitches) — `getKillswitch` + named override switches.
- [error-reporting](https://docs.shipeasy.ai/sdks/reference/swift/error-reporting) — `see()` structured error reporting.
- [testing](https://docs.shipeasy.ai/sdks/reference/swift/testing) — hermetic tests with an in-memory store + a stub transport.
- [openfeature](https://docs.shipeasy.ai/sdks/reference/swift/openfeature) — provider status (not shipped).
- [advanced](https://docs.shipeasy.ai/sdks/reference/swift/advanced) — private attributes, custom `AnonymousStore`, `anonymousId`, `refreshAssignments`.
