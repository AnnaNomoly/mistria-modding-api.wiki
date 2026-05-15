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

- [`MMAPI::Crafting::Enable`](API-MMAPI-Crafting-Enable.md)

### Types And Contexts

- [`MMAPI::Crafting::AfterCheckItemCraftableContext`](API-MMAPI-Crafting-AfterCheckItemCraftableContext.md)
- [`MMAPI::Crafting::AfterMaximumCraftsContext`](API-MMAPI-Crafting-AfterMaximumCraftsContext.md)
- [`MMAPI::Crafting::BeforePayComponentCostsContext`](API-MMAPI-Crafting-BeforePayComponentCostsContext.md)
- [`MMAPI::Crafting::Context`](API-MMAPI-Crafting-Context.md)

### Hooks

- [`MMAPI::Crafting::Hooks::AfterCheckItemCraftable`](API-MMAPI-Crafting-Hooks-AfterCheckItemCraftable.md)
- [`MMAPI::Crafting::Hooks::AfterMaximumCrafts`](API-MMAPI-Crafting-Hooks-AfterMaximumCrafts.md)
- [`MMAPI::Crafting::Hooks::AfterMenuClose`](API-MMAPI-Crafting-Hooks-AfterMenuClose.md)
- [`MMAPI::Crafting::Hooks::AfterMenuOpen`](API-MMAPI-Crafting-Hooks-AfterMenuOpen.md)
- [`MMAPI::Crafting::Hooks::BeforePayComponentCosts`](API-MMAPI-Crafting-Hooks-BeforePayComponentCosts.md)

### Functions

- [`MMAPI::Crafting::ForEachContext`](API-MMAPI-Crafting-ForEachContext.md)
- [`MMAPI::Crafting::TryContextFromInternalName`](API-MMAPI-Crafting-TryContextFromInternalName.md)
- [`MMAPI::Crafting::TryGetCurrentContext`](API-MMAPI-Crafting-TryGetCurrentContext.md)

