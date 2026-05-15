# API: MMAPI::Item::DropItemContext

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Context passed to [[MMAPI::Item::Hooks::BeforeDropItem|API-MMAPI-Item-Hooks-BeforeDropItem]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `bool IsItem(int item_id) const` | Returns true if the drop refers to the item with the given item_id. Transparently handles all three Arguments[0] shapes the game uses: a struct with an `item_id` member, an array of such structs (any entry matching counts), or a raw numeric item_id. |
| `bool IsItem(const std::string& internal_name) const` | Returns true if the drop refers to the item with the given internal recipe key (e.g. "ore_stone"). Resolves the name to an item_id via Item::GetIdFromInternalName. |
| `bool SetItem(int item_id)` | Replaces the drop with the given item_id. Only effective on the non-array path (struct or raw numeric `Arguments[0]`). On the array path, mods should iterate and mutate individual entries directly, or invoke `ctx.Drop(...)` to add new drops. Returns `true` if the item was substituted; returns `false` if `Arguments[0]` holds an array or the item lookup failed. |
| `bool SetItem(const std::string& internal_name)` | Replaces the drop with the item identified by the given internal recipe key. Only effective on the non-array path. |
| `void Drop(int item_id, double x, double y)` | Drops an item at the given coordinates using the script's Self/Other from this hook fire. Equivalent to `MMAPI::Item::Drop`, but reuses the hook's Self/Other rather than the latched Ari context. This re-invokes `drop_item` and will retrigger any registered `BeforeDropItem` callback, so guard against recursion. |
| `void Drop(const std::string& internal_name, double x, double y)` | Drops an item by internal recipe key. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
