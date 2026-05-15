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

- [[MMAPI::Inventory::Enable|API-MMAPI-Inventory-Enable]]

### Types And Contexts

- [[MMAPI::Inventory::AfterSlotDrainContext|API-MMAPI-Inventory-AfterSlotDrainContext]]
- [[MMAPI::Inventory::AfterSlotPopContext|API-MMAPI-Inventory-AfterSlotPopContext]]

### Hooks

- [[MMAPI::Inventory::Hooks::AfterSlotDrain|API-MMAPI-Inventory-Hooks-AfterSlotDrain]]
- [[MMAPI::Inventory::Hooks::AfterSlotPop|API-MMAPI-Inventory-Hooks-AfterSlotPop]]

### Functions

- [[MMAPI::Inventory::CountItem|API-MMAPI-Inventory-CountItem]]
- [[MMAPI::Inventory::RemoveItem|API-MMAPI-Inventory-RemoveItem]]

