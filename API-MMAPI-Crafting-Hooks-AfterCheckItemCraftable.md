# API: MMAPI::Crafting::Hooks::AfterCheckItemCraftable

> [[API Reference|API-Reference]] / [[MMAPI::Crafting|API-MMAPI-Crafting]]

Registers a callback that runs after the game's `check_item_craftable@CraftingMenu@CraftingMenu` script, the per-recipe "can I craft this right now" predicate. Use `ctx.SetResult(true)` to force craftability (typically paired with cancelling `pay_component_costs`).

## Syntax

```cpp
MMAPI::Status AfterCheckItemCraftable(
    void(*callback)(MMAPI::Crafting::AfterCheckItemCraftableContext&)
);
```

## Context

The callback receives [[MMAPI::Crafting::AfterCheckItemCraftableContext|API-MMAPI-Crafting-AfterCheckItemCraftableContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetResult()` | Returns the craftable verdict the game computed. |
| `ctx.SetResult(value)` | Replaces the verdict the game receives. Set `true` to force craftability. |

## Usage

```cpp
MMAPI::Crafting::Hooks::AfterCheckItemCraftable(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Crafting::Enable()`.

## Notes

This hook uses a context struct. The callback receives a mutable [[MMAPI::Crafting::AfterCheckItemCraftableContext|API-MMAPI-Crafting-AfterCheckItemCraftableContext]] reference.
