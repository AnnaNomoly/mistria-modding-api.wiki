# API: MMAPI::Dungeon::SpawnLadderContext

> [[API Reference|API-Reference]] / [[MMAPI::Dungeon|API-MMAPI-Dungeon]]

Context passed to [[MMAPI::Dungeon::Hooks::BeforeSpawnLadder|API-MMAPI-Dungeon-Hooks-BeforeSpawnLadder]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `void Cancel()` | Prevents the current `spawn_ladder@DungeonRunner@DungeonRunner` call from running, so no ladder is created for this fire. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
