# API: MMAPI::Damage::Hooks::AfterDamage

> [[API Reference|API-Reference]] / [[MMAPI::Damage|API-MMAPI-Damage]]

Registers a callback that runs after the game's damage script. The context exposes the boolean result returned by the script (typically `true` if the hit landed) plus a read-only view of the damage packet at the moment the script saw it, useful for gating downstream side-effects (counter-damage, lifesteal commits, set-bonus accumulators) on the actual outcome.

## Syntax

```cpp
MMAPI::Status AfterDamage(
    void(*callback)(MMAPI::Damage::AfterDamageContext&)
);
```

## Context

The callback receives [[MMAPI::Damage::AfterDamageContext|API-MMAPI-Damage-AfterDamageContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetResult()` | Returns the boolean result from the game's damage script. |
| `ctx.IsValid()` | Returns true when the damage packet is available. |
| `ctx.GetAmount()` | Returns the damage amount the game saw after any `BeforeDamage` mutations. |
| `ctx.IsCritical()` | Returns whether the packet was marked critical. |
| `ctx.GetKnockback()` | Returns whether the packet applied knockback. |
| `ctx.GetTarget()` | Returns the raw target value from the packet. |
| `ctx.IsTargetAri()` | Returns true if the target appears to be Ari. |
| `ctx.IsMiss()` | Returns true when the damage amount is `0.0`. |

## Parameters

`callback`
: A function called with a [[MMAPI::Damage::AfterDamageContext|API-MMAPI-Damage-AfterDamageContext]]. It exposes the script's return value plus a read-only view of the damage packet.

The context is intentionally read-only. Modifying damage, critical, or knockback after the script has run has no effect on the in-flight hit. Use [[BeforeDamage|API-MMAPI-Damage-Hooks-BeforeDamage]] for mutations, and cache the raw packet there if you need broader struct access after the script returns.

## Usage

```cpp
void HandleAfterDamage(MMAPI::Damage::AfterDamageContext& ctx)
{
    if (!ctx.GetResult())
        return;

    // Counter-damage Ari for 20% of the dealt damage when monsters were hit.
    if (!ctx.IsTargetAri())
    {
        int penalty = std::max(1, static_cast<int>(ctx.GetAmount() * 0.20));
        MMAPI::Player::ModifyHealth(-penalty);
    }
}

MMAPI::Damage::Hooks::AfterDamage(HandleAfterDamage);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
