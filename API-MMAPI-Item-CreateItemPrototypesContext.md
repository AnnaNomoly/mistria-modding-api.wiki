# API: MMAPI::Item::CreateItemPrototypesContext

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Context passed to [[MMAPI::Item::Hooks::AfterCreateItemPrototypes|API-MMAPI-Item-Hooks-AfterCreateItemPrototypes]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `YYTK::RValue GetItemPrototypes() const` | Returns the item prototypes array the game's create_item_prototypes script produced. Indexed by item_id; iterate with GetArrayEntry from the YYTK module interface. |
| `size_t Count() const` | Returns the number of entries in the item prototypes array. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
