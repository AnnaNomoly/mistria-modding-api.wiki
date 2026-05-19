# API: MMAPI::Monster::TryGetHitPoints

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Returns the current hit points for a live monster instance.

## Syntax

```cpp
std::optional<double> TryGetHitPoints(YYTK::CInstance* monster);
```

## Return Value

Returns `monster.hit_points`, or `std::nullopt` if the instance is null, the field is absent, non-numeric, or non-finite.
