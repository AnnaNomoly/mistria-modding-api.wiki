# API: MMAPI::Fish::TryGetLoot

> [[API Reference|API-Reference]] / [[MMAPI::Fish|API-MMAPI-Fish]]

Returns the raw loot struct from a live fish instance.

## Syntax

```cpp
YYTK::RValue TryGetLoot(YYTK::CInstance* fish);
```

## Return Value

Returns `fish.fish_loot`, or an undefined `YYTK::RValue` if `fish` is null or loot is not populated yet.

## Notes

Use [[MMAPI::Fish::HasLoot|API-MMAPI-Fish-HasLoot]] before reading loot fields in per-tick callbacks.
