# API: MMAPI::StatusEffect::RegisterStatusEffectContext

> [[API Reference|API-Reference]] / [[MMAPI::StatusEffect|API-MMAPI-StatusEffect]]

Context passed to [[MMAPI::StatusEffect::Hooks::BeforeRegisterStatusEffect|API-MMAPI-StatusEffect-Hooks-BeforeRegisterStatusEffect]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `MMAPI::StatusEffect::Ids GetStatusEffect() const` | Returns the status effect the game is about to register. |
| `double GetAmount() const` | Returns the effect amount or magnitude passed to the register call. The meaning is effect-specific. |
| `void SetAmount(double amount)` | Replaces the effect amount before the game registers it. If this is not called, MMAPI leaves the original amount argument unchanged. |
| `int GetStart() const` | Returns the unified game-time second used as the effect start time. |
| `int GetFinish() const` | Returns the unified game-time second used as the effect finish time. Persistent effects commonly use `MMAPI::StatusEffect::InfiniteDuration`. |
| `void SetFinish(int finish)` | Replaces the effect finish time before the game registers it. If this is not called, MMAPI leaves the original finish argument unchanged. |
| `void Cancel()` | Prevents the current status-effect register call from running. |

## Notes

MMAPI creates this context before calling your callback. Reading values from the context does not rewrite the game's original arguments. Only `SetAmount` and `SetFinish` write replacements back to the game.
