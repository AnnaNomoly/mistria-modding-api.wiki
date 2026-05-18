# API: MMAPI::Pet::IsHome

> [[API Reference|API-Reference]] / [[MMAPI::Pet|API-MMAPI-Pet]]

Returns whether the pet is physically at its home spot.

## Syntax

```cpp
bool IsHome();
```

## Notes

This wraps the game's `is_home@Pet@Pet` check. It is stricter than `GetLocation() == Location::Ids::PlayerHome`: `GetLocation` reflects the scheduled room, while `IsHome` reflects whether the pet has physically reached its home position.
