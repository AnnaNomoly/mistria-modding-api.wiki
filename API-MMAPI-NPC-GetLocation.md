# API: MMAPI::NPC::GetLocation

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Gets the NPC's current schedule/location state.

## Syntax

> Enums: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]], [[MMAPI::Location::Ids|API-MMAPI-Location-Ids]]

```cpp
std::optional<MMAPI::Location::Ids> GetLocation(MMAPI::NPC::Ids npc);
```

## Parameters

#### npc

The NPC to read.

## Usage

```cpp
auto location = MMAPI::NPC::GetLocation(MMAPI::NPC::Ids::Celine);
if (location && *location == MMAPI::Location::Ids::Town)
{
    MMAPI::Log::Info("Celine is scheduled in town.");
}
```

## Return Value

Returns the NPC's current location, or `std::nullopt` if the NPC data or location ID cannot be resolved.

## Notes

This reads `globalInstance.__npc_database[id].location_position.location_id`. It reflects where the game considers the NPC to be for schedule and itinerary purposes. It does not require a live `obj_npc` instance in the player's current room.
