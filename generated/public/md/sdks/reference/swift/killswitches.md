# Killswitches

Source: https://docs.shipeasy.ai/sdks/reference/swift/killswitches

> A killswitch reports whether a panic/disable switch is engaged. It returns a Bool — true means the switch is on (the thing it guards is killed). The value…

> **Note**
Generated from the SDK's own `/docs/` — also served raw at [`https://shipeasy-ai.github.io/sdk-swift/pages/killswitches.md`](https://shipeasy-ai.github.io/sdk-swift/pages/killswitches.md).

A killswitch reports whether a panic/disable switch is engaged. It returns a
`Bool` — `true` means the switch is **on** (the thing it guards is killed). The
value comes from the cached `/sdk/evaluate` response.

> Module: `ShipeasyFlags` — `FlagsModule()`. See [modules](https://github.com/shipeasy-ai/sdk-swift/blob/main/docs/pages/modules.md).

```swift
let client = shipeasyClient()!
await client.identify(["user_id": "u_123"])

let killed = await client.getKillswitch("panic_button")
if killed {
    // short-circuit the guarded path
}
```

`getKillswitch` returns `false` when the switch is absent or the assignments
aren't loaded yet.

## Named override switches

A killswitch can carry **named per-key override switches** (the dashboard
"switches" feature) — e.g. one switch per region or per site. Pass `switchKey:` to
read a named switch:

```swift
let killedEu = await client.getKillswitch("panic_button", switchKey: "eu_region")
```

When the named key has no explicit override configured, the result **falls back to
the killswitch's top-level value** — so a key you haven't set behaves exactly like
the un-keyed `getKillswitch("panic_button")` call.
