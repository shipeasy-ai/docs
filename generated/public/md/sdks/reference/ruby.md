# Shipeasy Ruby SDK — Overview

Source: https://docs.shipeasy.ai/sdks/reference/ruby

> shipeasy-sdk is the server-side Ruby gem for the Shipeasy hosted service: feature gates (flags), dynamic configs, killswitches, metric…

> **Note**
Generated from the SDK's own `/docs/` — also served raw at [`https://shipeasy-ai.github.io/sdk-ruby/pages/overview.md`](https://shipeasy-ai.github.io/sdk-ruby/pages/overview.md).

`shipeasy-sdk` is the server-side Ruby gem for the [Shipeasy](https://shipeasy.ai)
hosted service: feature gates (flags), dynamic configs, killswitches, metric tracking, and `see()` error reporting. It uses your **server key** and must never be embedded in a browser. It is
Rails-friendly but works in plain Ruby, Sinatra, Hanami, and serverless too.

## Mental model: configure once, bind a `Client` per user

There are exactly two things to learn:

1. **`Shipeasy.configure { |c| ... }`** — call it **once** at boot with your
   server key and an optional `attributes` transform (your user object → the
   Shipeasy attribute hash). This is the whole setup story.
2. **`Shipeasy::Client.new(user)`** — construct a cheap, **user-bound** handle per
   request and read with **no user argument** (the user is bound at construction).

```ruby
# boot (config/initializers/shipeasy.rb)
Shipeasy.configure do |c|
  c.api_key    = ENV.fetch("SHIPEASY_SERVER_KEY")
  c.attributes = ->(u) { { "user_id" => u.id, "plan" => u.plan } }
end

# per request — construct once per callsite (cheap; binds the user)
flags = Shipeasy::Client.new(current_user)

flags.get_flag("new_checkout")                       # NO user arg — bound at construction
flags.get_config("button_color")
flags.track("purchase", { revenue: 49 })             # on conversion
flags.get_killswitch("payments")
```

## Modules

The gem is one core plus six modules (flags, experiments, events, errors, i18n,
bug reports). `gem "shipeasy-sdk"` loads them all; require `shipeasy/core` plus
the ones you use and list them in `c.modules` to load nothing else. See
[modules](https://github.com/shipeasy-ai/sdk-ruby/blob/main/docs/pages/modules.md).

## What the bound `Client` does

Everything you need per request is on `Shipeasy::Client.new(user)` — no user
argument on any call:

- `get_flag(name, default: false)` · `get_flag_detail(name)`
- `get_config(name, decode = nil, default: nil)`
- `get_killswitch(name, switch_key = nil)`
- `track(event_name, props = {})`

Constructing a
`Shipeasy::Client.new(user)` before `Shipeasy.configure` raises `Shipeasy::Error`.

## The configure family

| call | when |
| --- | --- |
| [`Shipeasy.configure { ... }`](https://docs.shipeasy.ai/sdks/reference/ruby/configuration) | production — your server key |
| [`Shipeasy.configure_for_testing(...)`](https://docs.shipeasy.ai/sdks/reference/ruby/testing) | unit tests — no network, seed overrides |
| [`Shipeasy.configure_for_offline(...)`](https://docs.shipeasy.ai/sdks/reference/ruby/testing) | evaluate real rules from a snapshot / file |

After any of them, you read the same way: `Shipeasy::Client.new(user)`.

## Pages

- [installation](https://docs.shipeasy.ai/sdks/reference/ruby/installation) — gem, frameworks (Rails / Sinatra / serverless), `configure`
- [configuration](https://docs.shipeasy.ai/sdks/reference/ruby/configuration) — `Shipeasy.configure`, keys, attributes, one-shot vs poll, options
- [flags](https://docs.shipeasy.ai/sdks/reference/ruby/flags) — `get_flag` + `get_flag_detail`
- [configs](https://docs.shipeasy.ai/sdks/reference/ruby/configs) — `get_config`
- [killswitches](https://docs.shipeasy.ai/sdks/reference/ruby/killswitches) — `get_killswitch`, named switches
- [error-reporting](https://docs.shipeasy.ai/sdks/reference/ruby/error-reporting) — `see()` structured reporting
- [bug and feature reports](https://docs.shipeasy.ai/sdks/reference/ruby/bug-reports) — file tickets from your app, `scope` for one customer
- [testing](https://docs.shipeasy.ai/sdks/reference/ruby/testing) — `configure_for_testing`, `configure_for_offline`, overrides
- [openfeature](https://docs.shipeasy.ai/sdks/reference/ruby/openfeature) — `Shipeasy::OpenFeature::Provider`
- [advanced](https://docs.shipeasy.ai/sdks/reference/ruby/advanced) — anon-id middleware, private attributes, sticky bucketing, manual exposure, SSR
