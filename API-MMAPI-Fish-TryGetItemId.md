# API: MMAPI::Fish::TryGetItemId

> [[API Reference|API-Reference]] / [[MMAPI::Fish|API-MMAPI-Fish]]

Returns the item id that a live fish instance will reward on catch.

## Syntax

```cpp
std::optional<int> TryGetItemId(YYTK::CInstance* fish);
```

## Return Value

Returns `fish_loot.item.item_id`, or `std::nullopt` if `fish` is null, loot is not populated, or the item id cannot be read as a number.
