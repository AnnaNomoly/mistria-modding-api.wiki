# API: MMAPI::Crafting

Contains helpers and hooks for crafting menus and recipe checks.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Crafting::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [[MMAPI::Crafting::Enable|API-MMAPI-Crafting-Enable]]

### Types And Contexts

- [[MMAPI::Crafting::AfterCheckItemCraftableContext|API-MMAPI-Crafting-AfterCheckItemCraftableContext]]
- [[MMAPI::Crafting::AfterMaximumCraftsContext|API-MMAPI-Crafting-AfterMaximumCraftsContext]]
- [[MMAPI::Crafting::BeforePayComponentCostsContext|API-MMAPI-Crafting-BeforePayComponentCostsContext]]
- [[MMAPI::Crafting::Context|API-MMAPI-Crafting-Context]]

### Hooks

- [[MMAPI::Crafting::Hooks::AfterCheckItemCraftable|API-MMAPI-Crafting-Hooks-AfterCheckItemCraftable]]
- [[MMAPI::Crafting::Hooks::AfterMaximumCrafts|API-MMAPI-Crafting-Hooks-AfterMaximumCrafts]]
- [[MMAPI::Crafting::Hooks::AfterMenuClose|API-MMAPI-Crafting-Hooks-AfterMenuClose]]
- [[MMAPI::Crafting::Hooks::AfterMenuOpen|API-MMAPI-Crafting-Hooks-AfterMenuOpen]]
- [[MMAPI::Crafting::Hooks::BeforePayComponentCosts|API-MMAPI-Crafting-Hooks-BeforePayComponentCosts]]

### Functions

- [[MMAPI::Crafting::ForEachContext|API-MMAPI-Crafting-ForEachContext]]
- [[MMAPI::Crafting::TryContextFromInternalName|API-MMAPI-Crafting-TryContextFromInternalName]]
- [[MMAPI::Crafting::TryGetCurrentContext|API-MMAPI-Crafting-TryGetCurrentContext]]

