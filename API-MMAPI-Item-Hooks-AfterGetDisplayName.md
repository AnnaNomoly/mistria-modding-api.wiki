# API: MMAPI::Item::Hooks::AfterGetDisplayName

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Registers a callback that runs after the game resolves a live item's display name.

## Syntax

```cpp
MMAPI::Status AfterGetDisplayName(
    void(*callback)(MMAPI::Item::GetDisplayNameContext&)
);
```

## Context

The callback receives [[MMAPI::Item::GetDisplayNameContext|API-MMAPI-Item-GetDisplayNameContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetSelf()` | Returns the live item instance. |
| `ctx.GetItemId()` | Returns the item's `item_id`, or `-1` if unavailable. |
| `ctx.GetResolved()` | Returns the localized display name produced by the game. |
| `ctx.SetResolved(value)` | Replaces the display name the game receives. |

## Usage

```cpp
void HandleDisplayName(MMAPI::Item::GetDisplayNameContext& ctx)
{
    if (ctx.GetItemId() == 42)
        ctx.SetResolved(std::string(ctx.GetResolved()) + " +");
}

MMAPI::Item::Hooks::AfterGetDisplayName(HandleDisplayName);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Item::Enable()`.
