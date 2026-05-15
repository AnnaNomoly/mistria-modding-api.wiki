# API: MMAPI::Location::BeforeGoToRoomContext

> [[API Reference|API-Reference]] / [[MMAPI::Location|API-MMAPI-Location]]

Context passed to [[MMAPI::Location::Hooks::BeforeGoToRoom|API-MMAPI-Location-Hooks-BeforeGoToRoom]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `bool SetTargetRoom(const std::string& gm_room_name)` | Replaces the target room with the GM room identified by the given name (e.g. `"rm_mines_tide_ritual_chamber"`). Resolves the name via `asset_get_index`, validates the result is a room asset (`asset_get_type` == `MMAPI::Engine::AssetType::Room`), then writes `Arguments[0]`. No-op when the name does not resolve to a valid room asset. Returns `true` if the room asset was resolved and the target was updated. |
| `bool TryGetOriginalDestination(MMAPI::Location::Ids& destination) const` | Returns the destination location the game's `go_to_room` script was originally called with, snapshotted at hook entry. Subsequent `SetTargetRoom` mutations from this callback do not affect this value. `destination` receives the resolved location. Returns `true` if `Arguments[0]` was a room asset that mapped to a known location at hook entry. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
