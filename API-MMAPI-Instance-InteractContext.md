# API: MMAPI::Instance::InteractContext

> [[API Reference|API-Reference]] / [[MMAPI::Instance|API-MMAPI-Instance]]

Context passed to [[MMAPI::Instance::Hooks::BeforeInteract|API-MMAPI-Instance-Hooks-BeforeInteract]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `YYTK::CInstance* GetTarget() const` | The instance the player is interacting with (the interact script's Arguments[0] resolved to a CInstance*). |
| `int GetObjectId() const` | Convenience: the object_id of the target, or -1 if it can't be resolved. |
| `std::string_view GetObjectName() const` | Returns the GameMaker object name of the target (e.g. "obj_world_fountain"), or an empty view if the instance, its object, or its name pointer is unavailable. |
| `void Cancel()` | Prevents the original interact from running. Use to fully override default interact behavior with mod-specific handling (e.g. show a confirmation dialog or teleport). |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
