# API: MMAPI::Location::TryGetCurrentLocation

> [[API Reference|API-Reference]] / [[MMAPI::Location|API-MMAPI-Location]]

Gets the current location by looking up the player's current GM room in pre-computed `gm_room -> location_id` maps. The current GM room is tracked from the game's `goto_gm_room` script and the maps are built once at title-screen setup.

## Syntax

> Enum: [[MMAPI::Location::Ids|API-MMAPI-Location-Ids]]

```cpp
bool TryGetCurrentLocation(MMAPI::Location::Ids& location);
```

## Parameters

`location`
: Receives the current location when the function returns `true`.

## Usage

> Enum: [[MMAPI::Location::Ids|API-MMAPI-Location-Ids]]

```cpp
MMAPI::Location::Ids location;
if (MMAPI::Location::TryGetCurrentLocation(location) &&
    location == MMAPI::Location::Ids::Farm)
{
    // Ari is currently on the farm.
}
```

> [!IMPORTANT]
> Requires [[MMAPI::Location::Enable|API-MMAPI-Location-Enable]] to have been called.

## Return Value

`true` if the current room was matched to a known location; otherwise `false` (no GM-room transition has been observed yet, or the current room isn't a known location).
