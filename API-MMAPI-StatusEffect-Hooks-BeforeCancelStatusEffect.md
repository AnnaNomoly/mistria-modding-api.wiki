# API: MMAPI::StatusEffect::Hooks::BeforeCancelStatusEffect

> [[API Reference|API-Reference]] / [[MMAPI::StatusEffect|API-MMAPI-StatusEffect]]

Registers a callback that runs before the game cancels a status effect on Ari.

## Syntax

```cpp
MMAPI::Status BeforeCancelStatusEffect(
    void(*callback)(MMAPI::StatusEffect::CancelStatusEffectContext&)
);
```

## Context

The callback receives [[MMAPI::StatusEffect::CancelStatusEffectContext|API-MMAPI-StatusEffect-CancelStatusEffectContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetStatusEffect()` | Returns the status effect the game is about to cancel. |
| `ctx.Cancel()` | Prevents the status effect from being removed. |

## Parameters

`callback`
: A function called with a mutable [[MMAPI::StatusEffect::CancelStatusEffectContext|API-MMAPI-StatusEffect-CancelStatusEffectContext]]. Call `ctx.Cancel()` to prevent the status effect from being removed.

## Usage

> Enum: [[MMAPI::StatusEffect::Ids|API-MMAPI-StatusEffect-Ids]]

```cpp
void HandleCancelStatusEffect(MMAPI::StatusEffect::CancelStatusEffectContext& ctx)
{
    // Block the game from removing a specific effect.
    if (ctx.GetStatusEffect() == MMAPI::StatusEffect::Ids::Fairy)
        ctx.Cancel();
}

MMAPI::StatusEffect::Hooks::BeforeCancelStatusEffect(HandleCancelStatusEffect);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
