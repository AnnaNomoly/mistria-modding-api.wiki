# API: MMAPI::Inventory::AfterSlotPopContext

> [[API Reference|API-Reference]] / [[MMAPI::Inventory|API-MMAPI-Inventory]]

Context passed to [[MMAPI::Inventory::Hooks::AfterSlotPop|API-MMAPI-Inventory-Hooks-AfterSlotPop]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `bool IsValid() const` | Returns true if a popped item was produced (Result was a struct). |
| `YYTK::RValue GetItem() const` | Returns the popped item struct (the script's Result). Has the usual live-item members (item_id, infusion, prototype, etc.). Empty if `IsValid()` is false. |
| `int GetItemId() const` | Returns the item_id of the popped item, or -1 if no item was produced or the struct lacks an `item_id` member. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
