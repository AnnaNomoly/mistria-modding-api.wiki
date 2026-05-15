# API: MMAPI::Damage::AfterDamageContext

> [[API Reference|API-Reference]] / [[MMAPI::Damage|API-MMAPI-Damage]]

Context passed to [[MMAPI::Damage::Hooks::AfterDamage|API-MMAPI-Damage-Hooks-AfterDamage]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `bool GetResult() const` | Returns the boolean result returned by the game's damage script. Typically `true` indicates the hit landed (was applied to the target); `false` indicates it was rejected. |
| `bool IsValid() const` | Returns true if the damage packet is available. |
| `double GetAmount() const` | Gets the damage amount the game's damage script saw (post any BeforeDamage mutations). |
| `bool IsCritical() const` | Returns true if the damage packet was marked as a critical hit. |
| `bool GetKnockback() const` | Returns true if the damage packet applied knockback. |
| `YYTK::RValue GetTarget() const` | Gets the target value from the damage packet. |
| `bool IsTargetAri() const` | Returns true if the damage target was Ari. |
| `bool IsMiss() const` | Returns true if the damage amount was zero. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
