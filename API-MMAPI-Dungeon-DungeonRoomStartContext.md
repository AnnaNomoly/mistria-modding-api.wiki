# API: MMAPI::Dungeon::DungeonRoomStartContext

> [[API Reference|API-Reference]] / [[MMAPI::Dungeon|API-MMAPI-Dungeon]]

Context passed to [[MMAPI::Dungeon::Hooks::AfterDungeonRoomStart|API-MMAPI-Dungeon-Hooks-AfterDungeonRoomStart]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `YYTK::CInstance* GetDungeonRunner() const` | The live DungeonRunner instance (the script's Self at hook time). |
| `YYTK::CInstance* GetSelf() const` | Alias for `GetDungeonRunner()`; the script's Self at hook time. |
| `YYTK::CInstance* GetOther() const` | The script's Other at hook time. |
| `int GetFloorNumber() const` | The current dungeon floor number, 1-indexed. See MMAPI::Dungeon::GetFloorNumber. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
