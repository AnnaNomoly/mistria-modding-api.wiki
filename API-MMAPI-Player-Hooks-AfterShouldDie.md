# API: MMAPI::Player::Hooks::AfterShouldDie

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Registers a callback that runs after the game's `should_die@gml_Object_obj_ari_Create_0` script, the check the game runs when something would otherwise kill Ari. Read `ctx.GetWillDie()` to see the game's verdict: `true` means Ari is about to die from this event, `false` means the death was prevented (e.g. by an invulnerability shield). Useful as an "Ari died" signal for mods that need to reset state on death.

## Syntax

```cpp
MMAPI::Status AfterShouldDie(
    void(*callback)(MMAPI::Player::AfterShouldDieContext&)
);
```

## Context

The callback receives [[MMAPI::Player::AfterShouldDieContext|API-MMAPI-Player-AfterShouldDieContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetWillDie()` | Returns the game's death verdict for this check. `true` means Ari is about to die. |

## Usage

```cpp
MMAPI::Player::Hooks::AfterShouldDie(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Player::Enable()`.

## Notes

This hook uses a context struct. The callback receives a mutable [[MMAPI::Player::AfterShouldDieContext|API-MMAPI-Player-AfterShouldDieContext]] reference.
