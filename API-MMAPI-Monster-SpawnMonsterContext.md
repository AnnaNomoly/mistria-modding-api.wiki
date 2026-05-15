# API: MMAPI::Monster::SpawnMonsterContext

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Context passed to [[MMAPI::Monster::Hooks::BeforeMonsterSpawn|API-MMAPI-Monster-Hooks-BeforeMonsterSpawn]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `MMAPI::Monster::Ids GetMonster() const` | Returns the monster type being spawned. |
| `void SetMonster(MMAPI::Monster::Ids monster)` | Replaces the monster type to spawn. |
| `void Cancel()` | Prevents the game's spawn_monster script from running. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
