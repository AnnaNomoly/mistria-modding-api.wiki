# API: MMAPI::Instance::Hooks::BeforeInteract

> [[API Reference|API-Reference]] / [[MMAPI::Instance|API-MMAPI-Instance]]

Registers a callback that runs before the game's `interact` script, fires exactly once per interact-button press, on the object the player pressed against. Read `ctx.GetTarget()` for the instance, `ctx.GetObjectId()` / `ctx.GetObjectName()` for type filtering. Call `ctx.Cancel()` to fully override the game's interact handling (e.g. show a confirmation dialog or teleport instead of the default behavior). This is the right hook for "react to the player using my custom object". The sibling `BeforeAttemptInteract` fires every frame the player is near an interactable, which would auto-trigger any action-style logic on a per-frame basis.

## Syntax

```cpp
MMAPI::Status BeforeInteract(
    void(*callback)(MMAPI::Instance::InteractContext&)
);
```

## Context

The callback receives [[MMAPI::Instance::InteractContext|API-MMAPI-Instance-InteractContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetTarget()` | Returns the instance the player is interacting with. |
| `ctx.GetObjectId()` | Returns the target's object ID, or `-1` if unavailable. |
| `ctx.GetObjectName()` | Returns the target's GameMaker object name, or an empty string view if unavailable. |
| `ctx.Cancel()` | Prevents the current interact call from running. |

## Usage

```cpp
MMAPI::Instance::Hooks::BeforeInteract(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Instance::Enable()`.

## Notes

This hook uses a context struct. The callback receives a mutable [[MMAPI::Instance::InteractContext|API-MMAPI-Instance-InteractContext]] reference.
