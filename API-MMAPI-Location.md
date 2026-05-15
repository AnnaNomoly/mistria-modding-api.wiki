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

- [[MMAPI::Location::Enable|API-MMAPI-Location-Enable]]

### Types And Contexts

- [[MMAPI::Location::AfterGoToRoomContext|API-MMAPI-Location-AfterGoToRoomContext]]
- [[MMAPI::Location::BeforeGoToRoomContext|API-MMAPI-Location-BeforeGoToRoomContext]]
- [[MMAPI::Location::Ids|API-MMAPI-Location-Ids]]

### Hooks

- [[MMAPI::Location::Hooks::AfterGoToRoom|API-MMAPI-Location-Hooks-AfterGoToRoom]]
- [[MMAPI::Location::Hooks::AfterShowRoomTitle|API-MMAPI-Location-Hooks-AfterShowRoomTitle]]
- [[MMAPI::Location::Hooks::BeforeGoToRoom|API-MMAPI-Location-Hooks-BeforeGoToRoom]]

### Functions

- [[MMAPI::Location::ForEachId|API-MMAPI-Location-ForEachId]]
- [[MMAPI::Location::GetInternalName|API-MMAPI-Location-GetInternalName]]
- [[MMAPI::Location::IsCurrentLocation|API-MMAPI-Location-IsCurrentLocation]]
- [[MMAPI::Location::IsCurrentLocationIndoors|API-MMAPI-Location-IsCurrentLocationIndoors]]
- [[MMAPI::Location::IsCurrentLocationOutdoors|API-MMAPI-Location-IsCurrentLocationOutdoors]]
- [[MMAPI::Location::IsIndoors|API-MMAPI-Location-IsIndoors]]
- [[MMAPI::Location::IsOutdoors|API-MMAPI-Location-IsOutdoors]]
- [[MMAPI::Location::LocationIdToString|API-MMAPI-Location-LocationIdToString]]
- [[MMAPI::Location::TeleportAri|API-MMAPI-Location-TeleportAri]]
- [[MMAPI::Location::TryFromInternalName|API-MMAPI-Location-TryFromInternalName]]
- [[MMAPI::Location::TryGetCurrentLocation|API-MMAPI-Location-TryGetCurrentLocation]]

