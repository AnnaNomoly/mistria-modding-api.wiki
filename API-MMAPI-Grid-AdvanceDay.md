# API: MMAPI::Grid::AdvanceDay

> [[API Reference|API-Reference]] / [[MMAPI::Grid|API-MMAPI-Grid]]

Runs one in-game day's worth of progression for a single location's active grid.

This invokes the game's `new_day@Grid@Grid` script for the target location. It advances the same grid systems the natural sleep cycle advances, including bushes, trees, stumps, grass, crops, and forage in that grid.

## Syntax

> Enum: [[MMAPI::Location::Ids|API-MMAPI-Location-Ids]]

```cpp
MMAPI::Status AdvanceDay(MMAPI::Location::Ids location);
```

## Parameters

#### location

The location grid to advance by one day. The player must currently be in this location.

## Usage

```cpp
MMAPI::Location::Enable();

MMAPI::Status status = MMAPI::Grid::AdvanceDay(MMAPI::Location::Ids::Narrows);
if (!MMAPI::IsSuccess(status))
{
    MMAPI::Log::Warn("Grid advance failed: %s", MMAPI::ToString(status));
}
```

## Return Value

`MMAPI::Status::Success` if the grid daily tick was invoked.

`MMAPI::Status::InvalidParameter` if the current location cannot be resolved, the player is not currently in `location`, the grid entry cannot be resolved, or the underlying game script is unavailable.

`MMAPI::Status::NotInitialized` if [[MMAPI::Location::Enable|API-MMAPI-Location-Enable]] was not called.

## Notes

> [!WARNING]
> This is a holistic daily grid tick, not a narrow "advance bushes only" helper. It may regrow trees and stumps, restore grass, and progress crops or forage just like the normal sleep cycle.

> [!WARNING]
> The player must currently be in the target location. Running the game's grid daily tick against a non-active grid can wipe its runtime node data permanently. MMAPI refuses the call unless `location` matches [[MMAPI::Location::TryGetCurrentLocation|API-MMAPI-Location-TryGetCurrentLocation]].
