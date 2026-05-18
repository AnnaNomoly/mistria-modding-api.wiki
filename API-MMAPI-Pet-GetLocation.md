# API: MMAPI::Pet::GetLocation

> [[API Reference|API-Reference]] / [[MMAPI::Pet|API-MMAPI-Pet]]

Gets the pet's scheduled location.

## Syntax

```cpp
std::optional<MMAPI::Location::Ids> GetLocation();
```

## Return Value

The pet's location, or `std::nullopt` if the pet is not acquired or the location ID is unavailable.

## Notes

This reads `globalInstance.__pet.location_id`. It reflects the pet's scheduled room and does not require a live `obj_pet` instance in the player's current room.
