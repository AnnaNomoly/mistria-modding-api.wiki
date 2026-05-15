# API: MMAPI::Object::BeforeFurniturePlacedContext

> [[API Reference|API-Reference]] / [[MMAPI::Object|API-MMAPI-Object]]

Context passed to [[MMAPI::Object::Hooks::BeforeFurniturePlaced|API-MMAPI-Object-Hooks-BeforeFurniturePlaced]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `YYTK::RValue GetFurniture() const` | Returns the furniture being placed (write_furniture_to_location's Arguments[3]). Has members like object_id, top_left_x/y, write_size_x/y. |
| `int GetObjectId() const` | Convenience: object_id from the furniture struct, or -1 if it can't be resolved. |
| `std::optional<MMAPI::Object::Position> GetTopLeftPosition() const` | Convenience: top-left tile position of the furniture, or std::nullopt if unavailable. |
| `void Cancel()` | Prevents the placement from proceeding. Use to enforce per-object placement limits (e.g. "max 2 of this furniture per save"). |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
