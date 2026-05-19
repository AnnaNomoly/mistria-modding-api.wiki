# API: MMAPI::Monster::SetHitPoints

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Sets the current hit points for a live monster instance.

## Syntax

```cpp
bool SetHitPoints(YYTK::CInstance* monster, double value);
```

## Return Value

Returns `true` if `monster.hit_points` was written; otherwise `false`.

## Notes

This writes directly to `monster.hit_points` and bypasses the game's damage scripts.
