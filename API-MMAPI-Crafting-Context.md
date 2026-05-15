# API: MMAPI::Crafting::Context

Identifies the crafting station or crafting menu context used by crafting helpers.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Values

| Value | Meaning |
| ----- | ------- |
| `MMAPI::Crafting::Context::Blacksmithing` | The blacksmithing recipe context. |
| `MMAPI::Crafting::Context::Woodcrafting` | The woodcrafting recipe context. |
| `MMAPI::Crafting::Context::Cooking` | The cooking crafting station. |
| `MMAPI::Crafting::Context::Milling` | The milling recipe context. |
| `MMAPI::Crafting::Context::Refining` | The refining recipe context. |

## Related

- [`MMAPI::Crafting::ForEachContext`](API-MMAPI-Crafting-ForEachContext.md)
- [`MMAPI::Crafting::TryGetCurrentContext`](API-MMAPI-Crafting-TryGetCurrentContext.md)
- [`MMAPI::Crafting::TryContextFromInternalName`](API-MMAPI-Crafting-TryContextFromInternalName.md)
