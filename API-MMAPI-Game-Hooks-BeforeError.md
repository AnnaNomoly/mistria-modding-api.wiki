# API: MMAPI::Game::Hooks::BeforeError

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Registers a callback that runs before the game's `error` script. Read `ctx.GetMessage()` to inspect the error message; call `ctx.Cancel()` to swallow it (the original error script won't run for this fire). Use sparingly, silencing legitimate game errors masks bugs.

## Syntax

```cpp
MMAPI::Status BeforeError(
    void(*callback)(MMAPI::Game::BeforeErrorContext&)
);
```

## Context

The callback receives [[MMAPI::Game::BeforeErrorContext|API-MMAPI-Game-BeforeErrorContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetMessage()` | Returns the error message the game is about to log. |
| `ctx.Cancel()` | Prevents the game's `error` script from running for this fire. |

## Usage

```cpp
MMAPI::Game::Hooks::BeforeError(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Game::Enable()`.

## Notes

This hook uses a context struct. The callback receives a mutable [[MMAPI::Game::BeforeErrorContext|API-MMAPI-Game-BeforeErrorContext]] reference.
