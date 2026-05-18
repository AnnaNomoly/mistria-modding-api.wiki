# API: MMAPI::Location::TryGetCurrentLocation

> [[API Reference|API-Reference]] / [[MMAPI::Location|API-MMAPI-Location]]

Gets the current location by resolving the player's current GM room through MMAPI's pre-computed `gm_room -> location_id` maps.

The primary room name source is the `goto_gm_room` hook. If no hook-tracked room is available, MMAPI falls back to reading GameMaker's `room` built-in and resolving it with `room_get_name`. This covers save-load paths that do not pass through `goto_gm_room`.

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

`true` if the current room was matched to a known location; otherwise `false`.

Returns `false` if the `room` built-in is unset during early startup or room transitions, if `room_get_name` cannot resolve a room name, or if the resolved room is not in MMAPI's location map.
