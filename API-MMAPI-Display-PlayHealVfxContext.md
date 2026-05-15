# API: MMAPI::Display::PlayHealVfxContext

> [[API Reference|API-Reference]] / [[MMAPI::Display|API-MMAPI-Display]]

Context passed to [[MMAPI::Display::Hooks::BeforePlayHealVfx|API-MMAPI-Display-Hooks-BeforePlayHealVfx]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `void Cancel()` | Prevents the game's play_heal_vfx script from running this fire. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
