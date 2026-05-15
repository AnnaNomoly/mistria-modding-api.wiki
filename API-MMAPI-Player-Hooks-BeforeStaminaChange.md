# API: MMAPI::Player::Hooks::BeforeStaminaChange

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Registers a callback that runs before the game applies a stamina delta to Ari.

## Syntax

```cpp
MMAPI::Status BeforeStaminaChange(
    void(*callback)(MMAPI::Player::BeforeStaminaChangeContext&)
);
```

## Context

The callback receives [[MMAPI::Player::BeforeStaminaChangeContext|API-MMAPI-Player-BeforeStaminaChangeContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetAmount()` | Returns the stamina delta the game is about to apply. Negative values are costs and positive values are recovery. |
| `ctx.SetAmount(amount)` | Replaces the delta before the game applies it. |

## Parameters

`callback`
: A function called with a mutable context. Use `ctx.SetAmount()` to modify the delta before the game processes it.

## Usage

```cpp
void HandleStaminaChange(MMAPI::Player::BeforeStaminaChangeContext& ctx)
{
    // Cut stamina cost in half.
    if (ctx.GetAmount() < 0)
        ctx.SetAmount(ctx.GetAmount() / 2.0);
}

MMAPI::Player::Hooks::BeforeStaminaChange(HandleStaminaChange);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
