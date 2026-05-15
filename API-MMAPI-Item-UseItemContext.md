# API: MMAPI::Item::UseItemContext

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Context passed to [[MMAPI::Item::Hooks::BeforeUseItem|API-MMAPI-Item-Hooks-BeforeUseItem]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `int GetItemId() const` | Returns the `item_id` from the item-use argument, or `-1` if MMAPI could not read it. |
| `YYTK::CInstance* GetSelf() const` | Returns the script `Self` captured at hook time. Treat the pointer as borrowed. |
| `YYTK::CInstance* GetOther() const` | Returns the script `Other` captured at hook time. Treat the pointer as borrowed. |
| `void Cancel()` | Prevents the current `use_item` call from running. |
| `bool IsAriUse() const` | Returns true when Ari is using the item from her inventory, i.e. a player-initiated use. Identified by Self being a non-object instance (`m_Object == nullptr`) and Other being `obj_ari`. Mods that should only react to player actions (most teleport / consume behaviors) should gate on this. |
| `bool IsWorldUse() const` | Returns true when a world interactable (e.g. `obj_world_fountain`) is using the item rather than Ari. Identified by Self having a named `m_Object` (the world interactable) and Other being the global `Game` instance. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
