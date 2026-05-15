# API: MMAPI::Instance::AttemptInteractContext

> [[API Reference|API-Reference]] / [[MMAPI::Instance|API-MMAPI-Instance]]

Context passed to [[MMAPI::Instance::Hooks::BeforeAttemptInteract|API-MMAPI-Instance-Hooks-BeforeAttemptInteract]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `YYTK::CInstance* GetSelf() const` | The interactable instance currently being interacted with (the script's Self at hook time). |
| `std::string_view GetObjectName() const` | Returns the GameMaker object name of the interactable (e.g. "obj_dragonshrine", "obj_dungeon_elevator"), or an empty view if the instance, its object, or its name pointer is unavailable. The same guards MMAPI::Instance::IsNamed applies. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
