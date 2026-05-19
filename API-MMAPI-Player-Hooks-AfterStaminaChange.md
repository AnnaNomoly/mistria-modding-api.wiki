# API: MMAPI::Player::Hooks::AfterStaminaChange

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Registers a callback that runs after the game's modify_stamina script. Read `ctx.GetAmount()` for the amount actually applied (post any BeforeStaminaChange mutations), useful as a "stamina was really consumed this fire" signal for mods that bookkeep per-action costs.

## Syntax

```cpp
MMAPI::Status AfterStaminaChange(
    void(*callback)(MMAPI::Player::AfterStaminaChangeContext&)
);
```

## Context

The callback receives [[MMAPI::Player::AfterStaminaChangeContext|API-MMAPI-Player-AfterStaminaChangeContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetAmount()` | Returns the stamina delta the game saw after any `BeforeStaminaChange` mutations. Negative values are costs and positive values are recovery. |

## Usage

```cpp
MMAPI::Player::Hooks::AfterStaminaChange(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Player::Enable()`.

## Notes

This hook uses a context struct. The callback receives a mutable [[MMAPI::Player::AfterStaminaChangeContext|API-MMAPI-Player-AfterStaminaChangeContext]] reference.
