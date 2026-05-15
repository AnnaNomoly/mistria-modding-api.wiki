# API: MMAPI::Crafting::Context

> [[API Reference|API-Reference]] / [[MMAPI::Crafting|API-MMAPI-Crafting]]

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

- [[MMAPI::Crafting::ForEachContext|API-MMAPI-Crafting-ForEachContext]]
- [[MMAPI::Crafting::TryGetCurrentContext|API-MMAPI-Crafting-TryGetCurrentContext]]
- [[MMAPI::Crafting::TryContextFromInternalName|API-MMAPI-Crafting-TryContextFromInternalName]]
