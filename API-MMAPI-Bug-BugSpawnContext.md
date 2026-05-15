# API: MMAPI::Bug::BugSpawnContext

> [[API Reference|API-Reference]] / [[MMAPI::Bug|API-MMAPI-Bug]]

Context passed to [[MMAPI::Bug::Hooks::AfterBugSpawn|API-MMAPI-Bug-Hooks-AfterBugSpawn]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `YYTK::CInstance* GetBug() const` | Returns the live bug instance whose setup script just finished. Treat the pointer as borrowed. |
| `int GetItemId() const` | Returns the bug item ID passed to the setup script, or `-1` if MMAPI could not read it. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
