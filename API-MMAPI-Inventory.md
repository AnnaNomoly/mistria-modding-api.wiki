# API: MMAPI::Inventory

Contains inventory helpers and slot removal hooks.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Inventory::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [`MMAPI::Inventory::Enable`](API-MMAPI-Inventory-Enable.md)

### Types And Contexts

- [`MMAPI::Inventory::AfterSlotDrainContext`](API-MMAPI-Inventory-AfterSlotDrainContext.md)
- [`MMAPI::Inventory::AfterSlotPopContext`](API-MMAPI-Inventory-AfterSlotPopContext.md)

### Hooks

- [`MMAPI::Inventory::Hooks::AfterSlotDrain`](API-MMAPI-Inventory-Hooks-AfterSlotDrain.md)
- [`MMAPI::Inventory::Hooks::AfterSlotPop`](API-MMAPI-Inventory-Hooks-AfterSlotPop.md)

### Functions

- [`MMAPI::Inventory::CountItem`](API-MMAPI-Inventory-CountItem.md)
- [`MMAPI::Inventory::RemoveItem`](API-MMAPI-Inventory-RemoveItem.md)

