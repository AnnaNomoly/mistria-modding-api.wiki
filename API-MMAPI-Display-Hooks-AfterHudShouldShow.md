# API: MMAPI::Display::Hooks::AfterHudShouldShow

> [[API Reference|API-Reference]] / [[MMAPI::Display|API-MMAPI-Display]]

Registers a callback that runs after the game's `hud_should_show` script, the per-frame predicate that decides whether the HUD renders. Use `ctx.SetResult(false)` to hide the HUD, or `ctx.GetResult()` to inspect the game's verdict.

## Syntax

```cpp
MMAPI::Status AfterHudShouldShow(
    void(*callback)(MMAPI::Display::HudShouldShowContext&)
);
```

## Context

The callback receives [[MMAPI::Display::HudShouldShowContext|API-MMAPI-Display-HudShouldShowContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetResult()` | Returns the HUD visibility verdict the game computed. |
| `ctx.SetResult(value)` | Replaces whether the HUD should render for this check. |

## Usage

```cpp
MMAPI::Display::Hooks::AfterHudShouldShow(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Display::Enable()`.

## Notes

This hook uses a context struct. The callback receives a mutable [[MMAPI::Display::HudShouldShowContext|API-MMAPI-Display-HudShouldShowContext]] reference.
