# API: MMAPI::Display::PlayHealVfxContext

Context passed to [`MMAPI::Display::Hooks::BeforePlayHealVfx`](API-MMAPI-Display-Hooks-BeforePlayHealVfx.md).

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
