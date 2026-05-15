# API: MMAPI::Item::Hooks::AfterGetDisplayDescription

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Registers a callback that runs after the game resolves a live item's display description.

## Syntax

```cpp
MMAPI::Status AfterGetDisplayDescription(
    void(*callback)(MMAPI::Item::GetDisplayDescriptionContext&)
);
```

## Context

The callback receives [[MMAPI::Item::GetDisplayDescriptionContext|API-MMAPI-Item-GetDisplayDescriptionContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetSelf()` | Returns the live item instance. |
| `ctx.GetItemId()` | Returns the item's `item_id`, or `-1` if unavailable. |
| `ctx.GetResolved()` | Returns the localized description produced by the game. |
| `ctx.SetResolved(value)` | Replaces the description the game receives. |

## Usage

```cpp
void HandleDisplayDescription(MMAPI::Item::GetDisplayDescriptionContext& ctx)
{
    if (ctx.GetItemId() == 42)
        ctx.SetResolved(std::string(ctx.GetResolved()) + "\nModified by MyMod.");
}

MMAPI::Item::Hooks::AfterGetDisplayDescription(HandleDisplayDescription);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Item::Enable()`.
