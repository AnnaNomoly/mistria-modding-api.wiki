# API: MMAPI::Grid

Contains helpers for location grid progression.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

This namespace does not expose `Enable()`.

[[MMAPI::Grid::AdvanceDay|API-MMAPI-Grid-AdvanceDay]] requires [[MMAPI::Location::Enable|API-MMAPI-Location-Enable]] because it verifies the player's current location before invoking the game's grid daily tick.

## Pages

### Functions

- [[MMAPI::Grid::AdvanceDay|API-MMAPI-Grid-AdvanceDay]]
