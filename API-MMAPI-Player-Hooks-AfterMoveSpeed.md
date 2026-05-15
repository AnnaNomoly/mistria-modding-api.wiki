# API: MMAPI::Player::Hooks::AfterMoveSpeed

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Registers a callback that runs after the game calculates Ari's movement speed and lets your mod adjust the result.

## Syntax

```cpp
MMAPI::Status AfterMoveSpeed(
    void(*callback)(MMAPI::Player::MoveSpeedContext&)
);
```

## Context

The callback receives [[MMAPI::Player::MoveSpeedContext|API-MMAPI-Player-MoveSpeedContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetResult()` | Returns the movement speed calculated by the game. |
| `ctx.AddModifier(value)` | Adds a signed offset to the game's calculated speed. |
| `ctx.SetOverride(value)` | Forces the final movement speed to a specific value. |

## Parameters

`callback`
: A function called with a mutable [[MMAPI::Player::MoveSpeedContext|API-MMAPI-Player-MoveSpeedContext]] containing the game's computed speed. Use `ctx.AddModifier()` to add a signed offset, or `ctx.SetOverride()` to force a specific value.

## Usage

```cpp
void HandleMoveSpeed(MMAPI::Player::MoveSpeedContext& ctx)
{
    if (sprint_active)
        ctx.AddModifier(2.0);
}

MMAPI::Player::Hooks::AfterMoveSpeed(HandleMoveSpeed);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
