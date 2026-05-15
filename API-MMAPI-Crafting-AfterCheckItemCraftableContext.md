# API: MMAPI::Crafting::AfterCheckItemCraftableContext

> [[API Reference|API-Reference]] / [[MMAPI::Crafting|API-MMAPI-Crafting]]

Context passed to [[MMAPI::Crafting::Hooks::AfterCheckItemCraftable|API-MMAPI-Crafting-Hooks-AfterCheckItemCraftable]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `bool GetResult() const` | Returns the game's verdict on whether the item is craftable right now. |
| `void SetResult(bool value)` | Overrides the verdict the game receives. Set true to force craftability when materials are also being suppressed. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
