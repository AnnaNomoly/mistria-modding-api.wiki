# API: MMAPI::Item::GiveItemContext

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Context passed to [[MMAPI::Item::Hooks::BeforeGiveItem|API-MMAPI-Item-Hooks-BeforeGiveItem]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `int GetItemId() const` | Returns the item_id of the item being given, or -1 if Arguments[0] is null/not a struct or lacks an `item_id` member. |
| `bool IsItem(int item_id) const` | Returns true if the item being given matches the given item_id. |
| `bool IsItem(const std::string& internal_name) const` | Returns true if the item being given matches the given internal recipe key. |
| `bool SetInfusion(MMAPI::Infusion::Ids infusion)` | Sets the `infusion` member on the item struct. Returns `true` if the struct has an `infusion` member that was updated; otherwise returns `false`. |
| `int GetQuantity() const` | Returns the quantity being given, or 0 if Arguments[1] is null or non-numeric. |
| `void SetQuantity(int quantity)` | Overrides the quantity being given. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
