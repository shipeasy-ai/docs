# Dynamic configs — `get_config`

Source: https://docs.shipeasy.ai/sdks/reference/python/configs

> A config is a typed JSON value with targeting. After configure(), read it through the bound shipeasy.Client(user).

> **Note**
Generated from the SDK's own `/docs/` — also served raw at [`https://shipeasy-ai.github.io/sdk-python/pages/configs.md`](https://shipeasy-ai.github.io/sdk-python/pages/configs.md).

A config is a typed JSON value with targeting. After
[`configure()`](https://docs.shipeasy.ai/sdks/reference/python/configuration), read it through the bound
`shipeasy.Client(user)`.

> **Module:** `shipeasy.flags` (configs ride the flags blob). See [modules](https://github.com/shipeasy-ai/sdk-python/blob/main/docs/pages/modules.md).

```python
# construct once per callsite (cheap; binds the user)
client = shipeasy.Client(current_user)

config = client.get_config("billing_copy")
```

## Defaults

`get_config(name, decode=None, default=None)` returns `default` when the config
key is **absent** (or a `decode` raises):

```python
client.get_config("billing_copy", default={"title": "Welcome"})
```

## Typed decode

Pass a `decode` callable to project the raw JSON value into the shape you want.
It applies on top of any override; if it raises, the `default` is returned:

```python
client.get_config("limits", decode=lambda v: v["max"], default=0)
```
