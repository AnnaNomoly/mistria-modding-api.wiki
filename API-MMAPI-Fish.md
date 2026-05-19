# API: MMAPI::Fish

Contains hooks for fishing and diving reward celebrations, plus helpers for inspecting live fish instances.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Fish::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [[MMAPI::Fish::Enable|API-MMAPI-Fish-Enable]]

### Hooks

- [[MMAPI::Fish::Hooks::AfterDiveCelebration|API-MMAPI-Fish-Hooks-AfterDiveCelebration]]
- [[MMAPI::Fish::Hooks::AfterFishCelebration|API-MMAPI-Fish-Hooks-AfterFishCelebration]]

### Functions

- [[MMAPI::Fish::HasLoot|API-MMAPI-Fish-HasLoot]]
- [[MMAPI::Fish::TryGetItemId|API-MMAPI-Fish-TryGetItemId]]
- [[MMAPI::Fish::TryGetLoot|API-MMAPI-Fish-TryGetLoot]]
- [[MMAPI::Fish::TryMarkProcessed|API-MMAPI-Fish-TryMarkProcessed]]
