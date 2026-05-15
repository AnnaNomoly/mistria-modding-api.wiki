# API: MMAPI::Equipment

Contains hooks for equipment and infusion bonus calculations.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Equipment::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [`MMAPI::Equipment::Enable`](API-MMAPI-Equipment-Enable.md)

### Types And Contexts

- [`MMAPI::Equipment::EquipmentBonusContext`](API-MMAPI-Equipment-EquipmentBonusContext.md)

### Hooks

- [`MMAPI::Equipment::Hooks::AfterGetEquipmentBonus`](API-MMAPI-Equipment-Hooks-AfterGetEquipmentBonus.md)

