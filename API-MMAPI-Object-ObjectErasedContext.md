# API: MMAPI::Object::ObjectErasedContext

> [[API Reference|API-Reference]] / [[MMAPI::Object|API-MMAPI-Object]]

Context passed to [[MMAPI::Object::Hooks::AfterObjectErased|API-MMAPI-Object-Hooks-AfterObjectErased]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `YYTK::RValue GetObject() const` | Returns the object renderer being erased (the script's Arguments[0]). |
| `int GetObjectId() const` | Convenience: object_id of the object being erased, or -1 if it can't be resolved. |
| `std::optional<MMAPI::Object::Position> GetTopLeftPosition() const` | Convenience: top-left tile position of the object, or std::nullopt if unavailable. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
