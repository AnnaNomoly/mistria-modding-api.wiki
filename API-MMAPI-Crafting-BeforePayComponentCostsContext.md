# API: MMAPI::Crafting::BeforePayComponentCostsContext

> [[API Reference|API-Reference]] / [[MMAPI::Crafting|API-MMAPI-Crafting]]

Context passed to [[MMAPI::Crafting::Hooks::BeforePayComponentCosts|API-MMAPI-Crafting-Hooks-BeforePayComponentCosts]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `void Cancel()` | Prevents the game's pay_component_costs script from running this fire. The crafting proceeds, but no materials are consumed. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
