# API: MMAPI::Player::Hooks::BeforePickNode

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Registers a callback that runs before the game's `pick_node` script, the resource-node interaction routine for pickable nodes (ores, rocks, etc.). Use `ctx.GetDamageModifier()` / `ctx.SetDamageModifier(value)` to inspect or mutate the damage modifier (Arguments[4]). The game applies negative modifiers as the "charged tool damage penalty", set to 0 to clamp.

## Syntax

```cpp
MMAPI::Status BeforePickNode(
    void(*callback)(MMAPI::Player::NodeInteractionContext&)
);
```

## Context

The callback receives [[MMAPI::Player::NodeInteractionContext|API-MMAPI-Player-NodeInteractionContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetDamageModifier()` | Returns the node damage modifier from `Arguments[4]`. |
| `ctx.SetDamageModifier(value)` | Replaces the node damage modifier before the game processes it. |

## Usage

```cpp
MMAPI::Player::Hooks::BeforePickNode(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Player::Enable()`.

## Notes

This hook uses a context struct. The callback receives a mutable [[MMAPI::Player::NodeInteractionContext|API-MMAPI-Player-NodeInteractionContext]] reference.
