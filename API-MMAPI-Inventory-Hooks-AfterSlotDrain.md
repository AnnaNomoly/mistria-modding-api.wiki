# API: MMAPI::Inventory::Hooks::AfterSlotDrain

> [[API Reference|API-Reference]] / [[MMAPI::Inventory|API-MMAPI-Inventory]]

Registers a callback that runs after the game's `drain@InventorySlot@Inventory` script, the batch operation typically used for trashing a whole stack at once (e.g. via shift-click). Read `ctx.Count()` for the drained item count and use `ctx.ForEachItem([](YYTK::RValue item) { ... })` to inspect each. Note: drain fires for any multi-item removal, not just trashes. Same gating advice as `AfterSlotPop`.

## Syntax

```cpp
MMAPI::Status AfterSlotDrain(
    void(*callback)(MMAPI::Inventory::AfterSlotDrainContext&)
);
```

## Context

The callback receives [[MMAPI::Inventory::AfterSlotDrainContext|API-MMAPI-Inventory-AfterSlotDrainContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.IsValid()` | Returns true when the drain result contains a valid item container. |
| `ctx.GetItems()` | Returns the drained items container from the script result. |
| `ctx.Count()` | Returns the number of drained item structs, or `0` if unavailable. |
| `ctx.ForEachItem(fn)` | Calls `fn(item)` for each drained item struct in buffer order. |

## Usage

```cpp
MMAPI::Inventory::Hooks::AfterSlotDrain(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Inventory::Enable()`.

## Notes

This hook uses a context struct. The callback receives a mutable [[MMAPI::Inventory::AfterSlotDrainContext|API-MMAPI-Inventory-AfterSlotDrainContext]] reference.
