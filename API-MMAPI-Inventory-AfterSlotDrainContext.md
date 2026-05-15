# API: MMAPI::Inventory::AfterSlotDrainContext

> [[API Reference|API-Reference]] / [[MMAPI::Inventory|API-MMAPI-Inventory]]

Context passed to [[MMAPI::Inventory::Hooks::AfterSlotDrain|API-MMAPI-Inventory-Hooks-AfterSlotDrain]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `bool IsValid() const` | Returns true if drained items were produced (Result was a struct). |
| `YYTK::RValue GetItems() const` | Returns the drained items container (the script's Result). Use ForEachItem or pull the `__buffer` array yourself. |
| `size_t Count() const` | Returns the number of items in the drained set, or 0 if unavailable. |
| `void ForEachItem(Fn fn) const` | Calls `fn(item)` for each drained item struct in buffer order. The argument is a `YYTK::RValue` item struct. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
