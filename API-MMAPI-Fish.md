# API: MMAPI::Fish

Contains hooks for fishing and diving reward celebrations.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Fish::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [`MMAPI::Fish::Enable`](API-MMAPI-Fish-Enable.md)

### Hooks

- [`MMAPI::Fish::Hooks::AfterDiveCelebration`](API-MMAPI-Fish-Hooks-AfterDiveCelebration.md)
- [`MMAPI::Fish::Hooks::AfterFishCelebration`](API-MMAPI-Fish-Hooks-AfterFishCelebration.md)

