# API: MMAPI::Player::Hooks::BeforeHealthChange

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Registers a callback that runs before the game applies a health delta to Ari.

## Syntax

```cpp
MMAPI::Status BeforeHealthChange(
    void(*callback)(MMAPI::Player::BeforeHealthChangeContext&)
);
```

## Context

The callback receives [[MMAPI::Player::BeforeHealthChangeContext|API-MMAPI-Player-BeforeHealthChangeContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetAmount()` | Returns the health delta the game is about to apply. Negative values are damage and positive values are healing. |
| `ctx.SetAmount(amount)` | Replaces the delta before the game applies it. |

## Parameters

`callback`
: A function called with a mutable context. Use `ctx.SetAmount()` to modify the delta before the game processes it.

## Usage

```cpp
void HandleHealthChange(MMAPI::Player::BeforeHealthChangeContext& ctx)
{
    // Halve incoming damage.
    if (ctx.GetAmount() < 0)
        ctx.SetAmount(ctx.GetAmount() / 2.0);
}

MMAPI::Player::Hooks::BeforeHealthChange(HandleHealthChange);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
