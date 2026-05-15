# API: MMAPI::Object::FurniturePlacedContext

> [[API Reference|API-Reference]] / [[MMAPI::Object|API-MMAPI-Object]]

Context passed to [[MMAPI::Object::Hooks::AfterFurniturePlaced|API-MMAPI-Object-Hooks-AfterFurniturePlaced]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `YYTK::RValue GetFurniture() const` | Returns the placed-furniture struct (the script's Result). Has members like object_id, top_left_x/y, write_size_x/y. |
| `int GetObjectId() const` | Convenience: object_id from the furniture struct, or -1 if it can't be resolved. |
| `std::optional<MMAPI::Object::Position> GetTopLeftPosition() const` | Convenience: top-left tile position of the furniture, or std::nullopt if unavailable. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
