# API: MMAPI::Crafting::AfterMaximumCraftsContext

> [[API Reference|API-Reference]] / [[MMAPI::Crafting|API-MMAPI-Crafting]]

Context passed to [[MMAPI::Crafting::Hooks::AfterMaximumCrafts|API-MMAPI-Crafting-Hooks-AfterMaximumCrafts]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `int GetResult() const` | Returns the max-crafts count the game computed (usually based on available materials). |
| `void SetResult(int value)` | Overrides the max-crafts count the game receives. Set high (e.g. 999) to effectively remove the cap when materials are also being suppressed. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
