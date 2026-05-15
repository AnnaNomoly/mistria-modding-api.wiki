# API: MMAPI::Damage::Hooks::BeforeDamage

> [[API Reference|API-Reference]] / [[MMAPI::Damage|API-MMAPI-Damage]]

Registers a callback that runs before the game applies a damage packet.

## Syntax

```cpp
MMAPI::Status BeforeDamage(
    void(*callback)(MMAPI::Damage::BeforeDamageContext&)
);
```

## Context

The callback receives [[MMAPI::Damage::BeforeDamageContext|API-MMAPI-Damage-BeforeDamageContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.IsValid()` | Returns true when the damage packet is available. |
| `ctx.GetRawDamageData()` | Returns the raw damage packet. |
| `ctx.GetAmount()` | Returns the current damage amount. |
| `ctx.SetAmount(amount)` | Replaces the damage amount. |
| `ctx.IsCritical()` | Returns whether the packet is marked critical. |
| `ctx.SetCritical(value)` | Replaces whether the packet is marked critical. |
| `ctx.GetKnockback()` | Returns whether the packet applies knockback. |
| `ctx.SetKnockback(value)` | Replaces whether the packet applies knockback. |
| `ctx.GetCanPickGridObjects()` | Returns whether the packet can break pickable grid objects. |
| `ctx.SetCanPickGridObjects(value)` | Replaces whether the packet can break pickable grid objects. |
| `ctx.GetCanChopGridObjects()` | Returns whether the packet can chop choppable grid objects. |
| `ctx.SetCanChopGridObjects(value)` | Replaces whether the packet can chop choppable grid objects. |
| `ctx.GetTarget()` | Returns the raw target value from the packet. |
| `ctx.IsTargetAri()` | Returns true if the target appears to be Ari. |
| `ctx.IsMiss()` | Returns true when the damage amount is `0.0`. |

## Parameters

`callback`
: A function called with a mutable [[BeforeDamageContext|API-MMAPI-Damage-BeforeDamageContext]]. Modify the packet through the available accessors (`SetAmount`, `SetCritical`, `SetKnockback`).

## Usage

```cpp
void HandleDamage(MMAPI::Damage::BeforeDamageContext& ctx)
{
    if (!ctx.IsValid() || ctx.IsMiss() || ctx.IsTargetAri())
        return;

    ctx.SetCritical(true);
    ctx.SetAmount(9999.0);
}

MMAPI::Damage::Hooks::BeforeDamage(HandleDamage);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
