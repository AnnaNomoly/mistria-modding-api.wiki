# API: MMAPI::Pet::SetHeartPoints

> [[API Reference|API-Reference]] / [[MMAPI::Pet|API-MMAPI-Pet]]

Sets the pet's heart points.

## Syntax

```cpp
void SetHeartPoints(int value);
```

## Notes

Writes the `heart_points` field directly and does not fire [[BeforeHeartPointsChange|API-MMAPI-Pet-Hooks-BeforeHeartPointsChange]].
