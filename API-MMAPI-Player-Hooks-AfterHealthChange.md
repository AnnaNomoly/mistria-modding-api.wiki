# API: MMAPI::Player::Hooks::AfterHealthChange

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Registers a callback that runs after the game's `modify_health` script. Use this to fire set-bonus, threshold, or accumulator logic that should only react once the game has actually processed the change.

## Syntax

```cpp
MMAPI::Status AfterHealthChange(
    void(*callback)(MMAPI::Player::AfterHealthChangeContext&)
);
```

## Context

The callback receives [[MMAPI::Player::AfterHealthChangeContext|API-MMAPI-Player-AfterHealthChangeContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetAmount()` | Returns the health delta the game saw after any `BeforeHealthChange` mutations. Negative values are damage and positive values are healing. |

## Parameters

`callback`
: A function called with a [[MMAPI::Player::AfterHealthChangeContext|API-MMAPI-Player-AfterHealthChangeContext]]. Read `ctx.GetAmount()` for the final delta the game applied, already includes any `BeforeHealthChange` mutations. Negative values are damage; positive values are healing.

## Usage

```cpp
void HandleAfterHealthChange(MMAPI::Player::AfterHealthChangeContext& ctx)
{
    // Trigger a low-health set bonus once Ari drops to or below 30% HP from a damage tick.
    if (ctx.GetAmount() >= 0.0)
        return;

    double current = MMAPI::Player::GetHealth().ToDouble();
    double max     = MMAPI::Player::GetMaxHealth().ToDouble();
    if (current <= max * 0.30)
        TriggerFleeBuff();
}

MMAPI::Player::Hooks::AfterHealthChange(HandleAfterHealthChange);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
