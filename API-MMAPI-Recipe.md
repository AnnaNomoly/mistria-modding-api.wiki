# API: MMAPI::Recipe

Contains recipe unlock/component helpers and infusion generation hooks.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Recipe::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [`MMAPI::Recipe::Enable`](API-MMAPI-Recipe-Enable.md)

### Types And Contexts

- [`MMAPI::Recipe::GenerateInfusionsContext`](API-MMAPI-Recipe-GenerateInfusionsContext.md)

### Hooks

- [`MMAPI::Recipe::Hooks::AfterGenerateInfusions`](API-MMAPI-Recipe-Hooks-AfterGenerateInfusions.md)

### Functions

- [`MMAPI::Recipe::IsUnlocked`](API-MMAPI-Recipe-IsUnlocked.md)
- [`MMAPI::Recipe::SetComponentCount`](API-MMAPI-Recipe-SetComponentCount.md)
- [`MMAPI::Recipe::SetComponentDuration`](API-MMAPI-Recipe-SetComponentDuration.md)
- [`MMAPI::Recipe::Unlock`](API-MMAPI-Recipe-Unlock.md)

