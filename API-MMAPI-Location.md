# API: MMAPI::Location

Contains location identifiers, room transition helpers, and room transition hooks.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Location::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [`MMAPI::Location::Enable`](API-MMAPI-Location-Enable.md)

### Types And Contexts

- [`MMAPI::Location::AfterGoToRoomContext`](API-MMAPI-Location-AfterGoToRoomContext.md)
- [`MMAPI::Location::BeforeGoToRoomContext`](API-MMAPI-Location-BeforeGoToRoomContext.md)
- [`MMAPI::Location::Ids`](API-MMAPI-Location-Ids.md)

### Hooks

- [`MMAPI::Location::Hooks::AfterGoToRoom`](API-MMAPI-Location-Hooks-AfterGoToRoom.md)
- [`MMAPI::Location::Hooks::AfterShowRoomTitle`](API-MMAPI-Location-Hooks-AfterShowRoomTitle.md)
- [`MMAPI::Location::Hooks::BeforeGoToRoom`](API-MMAPI-Location-Hooks-BeforeGoToRoom.md)

### Functions

- [`MMAPI::Location::ForEachId`](API-MMAPI-Location-ForEachId.md)
- [`MMAPI::Location::LocationIdToString`](API-MMAPI-Location-LocationIdToString.md)
- [`MMAPI::Location::TeleportAri`](API-MMAPI-Location-TeleportAri.md)
- [`MMAPI::Location::TryGetCurrentLocation`](API-MMAPI-Location-TryGetCurrentLocation.md)

