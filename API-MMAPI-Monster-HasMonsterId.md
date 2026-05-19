# API: MMAPI::Monster::HasMonsterId

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Returns whether a live monster instance has a readable `monster_id`.

## Syntax

```cpp
bool HasMonsterId(YYTK::CInstance* monster);
```

## Return Value

Returns `true` if `monster.monster_id` exists and is numeric; otherwise `false`.
