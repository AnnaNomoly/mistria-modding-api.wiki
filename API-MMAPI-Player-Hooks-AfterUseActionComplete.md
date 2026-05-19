# API: MMAPI::Player::Hooks::AfterUseActionComplete

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Registers a callback that fires once when Ari's use-item action completes, the rising edge of `state == HoldToUse && state.did_action == true` in Ari's FSM. This is the right signal for "the item-use animation has played to its consume point" (eating, drinking, throwing, etc.). `Item::Hooks::BeforeUseItem` fires at the *start* of the use; this fires at the *end*. Edge-detected: fires at most once per use action, not every frame did_action stays true. Edge state is reset on return to title. Read `ctx.GetItemId()` for the item Ari was using (sourced from the most recent non-undefined held_item observation, survives the consume-then-resolve gap), and `ctx.GetSelf()` for the obj_ari instance.

## Syntax

```cpp
MMAPI::Status AfterUseActionComplete(
    void(*callback)(MMAPI::Player::AfterUseActionContext&)
);
```

## Context

The callback receives [[MMAPI::Player::AfterUseActionContext|API-MMAPI-Player-AfterUseActionContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetItemId()` | Returns the item ID Ari was using when the action completed, using the latest non-empty held-item observation. |
| `ctx.GetSelf()` | Returns Ari's live `obj_ari` instance. Treat the pointer as borrowed. |

## Usage

```cpp
MMAPI::Player::Hooks::AfterUseActionComplete(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Player::Enable()`.

## Notes

This hook uses a context struct. The callback receives a mutable [[MMAPI::Player::AfterUseActionContext|API-MMAPI-Player-AfterUseActionContext]] reference.
