# API: MMAPI::NPC::IsAtLocation

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Returns whether an NPC's current schedule/location state matches a location.

## Syntax

> Enums: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]], [[MMAPI::Location::Ids|API-MMAPI-Location-Ids]]

```cpp
bool IsAtLocation(MMAPI::NPC::Ids npc, MMAPI::Location::Ids location);
```

## Parameters

#### npc

The NPC to check.

#### location

The location to compare against.

## Usage

```cpp
if (MMAPI::NPC::IsAtLocation(MMAPI::NPC::Ids::Adeline, MMAPI::Location::Ids::ManorHouseEntry))
{
    MMAPI::Log::Info("Adeline is at the manor.");
}
```

## Return Value

`true` if [[GetLocation|API-MMAPI-NPC-GetLocation]] resolves a location and it equals `location`; otherwise `false`.

## Notes

This is a convenience wrapper over `GetLocation`. Like `GetLocation`, it checks the NPC's schedule/location state, not whether an NPC instance is currently visible in the player's room.
