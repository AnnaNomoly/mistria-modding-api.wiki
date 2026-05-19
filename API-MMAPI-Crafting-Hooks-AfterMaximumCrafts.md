# API: MMAPI::Crafting::Hooks::AfterMaximumCrafts

> [[API Reference|API-Reference]] / [[MMAPI::Crafting|API-MMAPI-Crafting]]

Registers a callback that runs after the game's `maximum_crafts@CraftingMenu@CraftingMenu` script, the per-recipe "how many of this can I make right now" computation, usually bounded by available materials. Use `ctx.SetResult(int)` to override the cap.

## Syntax

```cpp
MMAPI::Status AfterMaximumCrafts(
    void(*callback)(MMAPI::Crafting::AfterMaximumCraftsContext&)
);
```

## Context

The callback receives [[MMAPI::Crafting::AfterMaximumCraftsContext|API-MMAPI-Crafting-AfterMaximumCraftsContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetResult()` | Returns the maximum craft count the game computed. |
| `ctx.SetResult(value)` | Replaces the maximum craft count the game receives. |

## Usage

```cpp
MMAPI::Crafting::Hooks::AfterMaximumCrafts(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Crafting::Enable()`.

## Notes

This hook uses a context struct. The callback receives a mutable [[MMAPI::Crafting::AfterMaximumCraftsContext|API-MMAPI-Crafting-AfterMaximumCraftsContext]] reference.
