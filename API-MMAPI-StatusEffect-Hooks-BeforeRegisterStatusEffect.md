# API: MMAPI::StatusEffect::Hooks::BeforeRegisterStatusEffect

> [[API Reference|API-Reference]] / [[MMAPI::StatusEffect|API-MMAPI-StatusEffect]]

Registers a callback that runs before the game registers a status effect on Ari.

## Syntax

```cpp
MMAPI::Status BeforeRegisterStatusEffect(
    void(*callback)(MMAPI::StatusEffect::RegisterStatusEffectContext&)
);
```

## Context

The callback receives [[MMAPI::StatusEffect::RegisterStatusEffectContext|API-MMAPI-StatusEffect-RegisterStatusEffectContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetStatusEffect()` | Returns the status effect the game is about to register. |
| `ctx.GetAmount()` | Returns the effect amount or magnitude. |
| `ctx.SetAmount(amount)` | Replaces the effect amount before registration. |
| `ctx.GetStart()` | Returns the unified game-time start second. |
| `ctx.GetFinish()` | Returns the unified game-time finish second. |
| `ctx.SetFinish(finish)` | Replaces the finish time before registration. |
| `ctx.Cancel()` | Prevents the status effect from being registered. |

## Parameters

`callback`
: A function called with a mutable [[MMAPI::StatusEffect::RegisterStatusEffectContext|API-MMAPI-StatusEffect-RegisterStatusEffectContext]]. Use `ctx.SetAmount()` to modify the magnitude, `ctx.SetFinish()` to adjust the end time, or `ctx.Cancel()` to prevent registration entirely.

Reading from the context does not rewrite the game's original arguments. Only values changed with `ctx.SetAmount()` or `ctx.SetFinish()` are written back before registration continues.

## Usage

> Enum: [[MMAPI::StatusEffect::Ids|API-MMAPI-StatusEffect-Ids]]

```cpp
void HandleRegisterStatusEffect(MMAPI::StatusEffect::RegisterStatusEffectContext& ctx)
{
    if (ctx.GetStatusEffect() == MMAPI::StatusEffect::Ids::Frozen)
        ctx.Cancel();
}

MMAPI::StatusEffect::Hooks::BeforeRegisterStatusEffect(HandleRegisterStatusEffect);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
