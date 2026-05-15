# API: MMAPI::Player::Hooks::BeforeManaChange

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Registers a callback that runs before the game applies a mana delta to Ari.

## Syntax

```cpp
MMAPI::Status BeforeManaChange(
    void(*callback)(MMAPI::Player::BeforeManaChangeContext&)
);
```

## Context

The callback receives [[MMAPI::Player::BeforeManaChangeContext|API-MMAPI-Player-BeforeManaChangeContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetAmount()` | Returns the mana delta the game is about to apply. Negative values are costs and positive values are recovery. |
| `ctx.SetAmount(amount)` | Replaces the delta before the game applies it. |

## Parameters

`callback`
: A function called with a mutable context. Use `ctx.SetAmount()` to modify the delta before the game processes it.

## Usage

```cpp
void HandleManaChange(MMAPI::Player::BeforeManaChangeContext& ctx)
{
    // Reduce mana cost by 25%.
    if (ctx.GetAmount() < 0)
        ctx.SetAmount(ctx.GetAmount() * 0.75);
}

MMAPI::Player::Hooks::BeforeManaChange(HandleManaChange);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
