# API: MMAPI::Inventory::Hooks::AfterSlotPop

> [[API Reference|API-Reference]] / [[MMAPI::Inventory|API-MMAPI-Inventory]]

Registers a callback that runs after the game's `pop@InventorySlot@Inventory` script, the single-item operation typically used for trashing one item or popping the top item off a stack. Read `ctx.GetItemId()` / `ctx.GetItem()` to inspect the popped item. Note: pop fires for any single-item removal, not just trashes. Mods that only care about the trash flow typically gate on `Engine::AudioIsPlaying(<trash sound asset>)` inside the callback, since the trash sound effect plays around the pop.

## Syntax

```cpp
MMAPI::Status AfterSlotPop(
    void(*callback)(MMAPI::Inventory::AfterSlotPopContext&)
);
```

## Context

The callback receives [[MMAPI::Inventory::AfterSlotPopContext|API-MMAPI-Inventory-AfterSlotPopContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.IsValid()` | Returns true when the pop result contains a valid item struct. |
| `ctx.GetItem()` | Returns the popped item struct from the script result. |
| `ctx.GetItemId()` | Returns the popped item's `item_id`, or `-1` if unavailable. |

## Usage

```cpp
MMAPI::Inventory::Hooks::AfterSlotPop(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Inventory::Enable()`.

## Notes

This hook uses a context struct. The callback receives a mutable [[MMAPI::Inventory::AfterSlotPopContext|API-MMAPI-Inventory-AfterSlotPopContext]] reference.
