# API: MMAPI::Pet::ModifyHeartPoints

> [[API Reference|API-Reference]] / [[MMAPI::Pet|API-MMAPI-Pet]]

Adjusts the pet's heart points by a signed amount.

## Syntax

```cpp
void ModifyHeartPoints(int amount);
```

## Notes

Writes the `heart_points` field directly and does not fire [[BeforeHeartPointsChange|API-MMAPI-Pet-Hooks-BeforeHeartPointsChange]].
