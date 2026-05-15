# API: MMAPI::Damage::BeforeDamageContext

> [[API Reference|API-Reference]] / [[MMAPI::Damage|API-MMAPI-Damage]]

Wraps the mutable damage packet passed to the game's damage script. Used by [[Hooks::BeforeDamage|API-MMAPI-Damage-Hooks-BeforeDamage]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `bool IsValid() const` | Returns true when the damage packet is available. |
| `YYTK::RValue GetRawDamageData() const` | Returns the raw damage packet passed to the game's damage script. |
| `double GetAmount() const` | Returns the current damage amount. |
| `void SetAmount(double amount)` | Replaces the damage amount before the game applies it. |
| `bool IsCritical() const` | Returns whether the packet is marked as a critical hit. |
| `void SetCritical(bool critical)` | Replaces whether the packet is marked as a critical hit. |
| `bool GetKnockback() const` | Returns whether the packet applies knockback. |
| `void SetKnockback(bool knockback)` | Replaces whether the packet applies knockback. |
| `bool GetCanPickGridObjects() const` | Returns whether the packet can break pickable grid objects. |
| `void SetCanPickGridObjects(bool can_pick)` | Replaces whether the packet can break pickable grid objects. |
| `bool GetCanChopGridObjects() const` | Returns whether the packet can chop choppable grid objects. |
| `void SetCanChopGridObjects(bool can_chop)` | Replaces whether the packet can chop choppable grid objects. |
| `YYTK::RValue GetTarget() const` | Returns the raw target value from the packet. |
| `bool IsTargetAri() const` | Returns true if the target appears to be Ari. |
| `bool IsMiss() const` | Returns true when the damage amount is `0.0`. |

## Usage

```cpp
void VanquishEnemies(MMAPI::Damage::BeforeDamageContext& damage)
{
    if (!damage.IsValid())
        return;

    if (damage.IsTargetAri())
        return;

    if (damage.IsMiss())
        return;

    damage.SetCritical(true);
    damage.SetAmount(9999.0);
}
```

## Notes

`BeforeDamageContext` modifies the original damage packet before the game applies it.

> [!IMPORTANT]
> `IsTargetAri()` is based on the target value observed in the game's damage packet.
