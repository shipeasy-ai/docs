# Overview

Source: https://docs.shipeasy.ai/sdks/reference/php

> shipeasy/shipeasy is the PHP server SDK for Shipeasy — feature flags (gates), dynamic configs, killswitches, metric tracking, see() error…

> **Note**
Generated from the SDK's own `/docs/` — also served raw at [`https://shipeasy-ai.github.io/sdk-php/pages/overview.md`](https://shipeasy-ai.github.io/sdk-php/pages/overview.md).

`shipeasy/shipeasy` is the **PHP server SDK** for Shipeasy — feature flags
(gates), dynamic configs, killswitches, metric tracking,
and `see()` error reporting. It targets **PHP 8.1+** and runs
anywhere PHP runs: plain PHP, Laravel, Symfony, WordPress, Slim. It is PHP-FPM
friendly — `Shipeasy\configure()` fetches once per request, with **no background
poll thread**.

## Quickstart

Configure the process-wide SDK **once** at startup, then bind a user per request
with `new Shipeasy\Client($user)`:

```php
use function Shipeasy\configure;
use Shipeasy\Client;

// once, at startup — pass the SERVER key (never the client key):
configure($_ENV['SHIPEASY_SERVER_KEY']);

// per request — bind the user, then read:
$client  = new Client($currentUser);              // construct once per callsite
$enabled = $client->getFlag('new_checkout');      // bool
```

That is the whole mental model: one `configure()` at boot, one
`new Client($user)` per request, and the bound client answers every read.

## What the bound `Client` gives you

`new Client($user)` is **cheap**: it runs the configured `attributes` transform
on your user once, merges the request's `__se_anon_id` for logged-out traffic,
and then forwards every call to the configured SDK with that user baked in — so
no read takes a user argument:

```php
$client = new Client($currentUser);                // construct once per callsite

$enabled = $client->getFlag('new_checkout');                       // gate
$copy    = $client->getConfig('billing_copy');                     // dynamic config
$panic   = $client->getKillswitch('payments_panic');               // killswitch
$client->track('checkout_completed', ['amount' => 49]);            // metric event
```

Constructing a `Client` before `configure()` throws `RuntimeException`.

## Package-level helpers

A handful of package-level functions cover the cases that aren't per-user reads —
all backed by the same configured SDK, so you never construct anything heavy:

- `Shipeasy\configure()` / `configureForTesting()` / `configureForOffline()` — setup.
- `Shipeasy\overrideFlag()` / `overrideConfig()` / `clearOverrides()` — test overrides.
- `Shipeasy\withRequestOverrides()` — scope the signed DevTools `se_ov` cookie around a request so server reads honour it (automatic under PHP-FPM; see [Advanced](https://docs.shipeasy.ai/sdks/reference/php/advanced)).
- `Shipeasy\see()` / `seeViolation()` / `controlFlowException()` — error reporting.
- `Shipeasy\bootstrapScriptTag()` / `i18nScriptTag()` / `devtoolsScriptTag()` — SSR script tags (every argument optional; defaults from `configure()`).
- `Shipeasy\t()` / `i18nLocale()` / `i18nFormat()` / `i18nHeadTags()` / `i18nInlineData()` — server-side i18n (translate, locale, formatters, head tags).
- `Shipeasy\onChange()` — change listener (long-running runtimes only).
- `Shipeasy\createBug()` / `createFeatureRequest()` — public bug / feature intake (client key).

The SDK is **modular**: a core plus six modules (flags, experiments, events,
errors, i18n, bug reports). Pass `'modules' => [...]` to `configure()` to load
and fetch only what you use; leave it out and everything starts. See
[Modules](https://github.com/shipeasy-ai/sdk-php/blob/main/docs/pages/modules.md).

## Pages

- [Installation](https://docs.shipeasy.ai/sdks/reference/php/installation) — `composer require` + per-framework wiring + the full `configure()` reference.
- [Configuration](https://docs.shipeasy.ai/sdks/reference/php/configuration) — the `configure()` options in detail.
- [Flags](https://docs.shipeasy.ai/sdks/reference/php/flags) — `getFlag` / `getFlagDetail`.
- [Configs](https://docs.shipeasy.ai/sdks/reference/php/configs) — `getConfig`.
- [Killswitches](https://docs.shipeasy.ai/sdks/reference/php/killswitches) — `getKillswitch`.
- [Error reporting](https://docs.shipeasy.ai/sdks/reference/php/error-reporting) — `see()` / `controlFlowException()`.
- [Bug and feature reports](https://docs.shipeasy.ai/sdks/reference/php/bug-reports) — `createBug()` / `createFeatureRequest()`, `scope` for one customer.
- [Testing](https://docs.shipeasy.ai/sdks/reference/php/testing) — `configureForTesting()` / `configureForOffline()` + overrides.
- [OpenFeature](https://docs.shipeasy.ai/sdks/reference/php/openfeature) — `ShipeasyProvider`.
- [Advanced](https://docs.shipeasy.ai/sdks/reference/php/advanced) — manual exposure, private attributes, sticky bucketing, anonymous-id bucketing, snapshots.
