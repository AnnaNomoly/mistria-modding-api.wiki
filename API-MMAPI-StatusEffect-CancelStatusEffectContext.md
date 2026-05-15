# API: MMAPI::StatusEffect::CancelStatusEffectContext

> [[API Reference|API-Reference]] / [[MMAPI::StatusEffect|API-MMAPI-StatusEffect]]

Context passed to [[MMAPI::StatusEffect::Hooks::BeforeCancelStatusEffect|API-MMAPI-StatusEffect-Hooks-BeforeCancelStatusEffect]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `MMAPI::StatusEffect::Ids GetStatusEffect() const` | Returns the status effect the game is about to cancel. |
| `void Cancel()` | Prevents the current status-effect cancel call from running, leaving the effect active. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
