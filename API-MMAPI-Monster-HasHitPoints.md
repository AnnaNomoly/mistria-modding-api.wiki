# API: MMAPI::Monster::HasHitPoints

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Returns whether a live monster instance has readable hit points.

## Syntax

```cpp
bool HasHitPoints(YYTK::CInstance* monster);
```

## Return Value

Returns `true` if `monster.hit_points` exists, is numeric, and is finite; otherwise `false`.
