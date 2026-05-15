# API: MMAPI::Item::GetTreasureContext

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Context passed to [[MMAPI::Item::Hooks::BeforeGetTreasure|API-MMAPI-Item-Hooks-BeforeGetTreasure]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `int GetObjectId() const` | Returns the object_id of the source that triggered the treasure roll, resolved from the script's Self (preferred) or Other. Returns -1 if neither exposes an `object_id` member. |
| `std::string_view GetObjectName() const` | Returns the internal object name resolved from object_id (e.g. "obj_dungeon_treasure_chest"), or an empty view if object_id is -1 or the name could not be resolved. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
