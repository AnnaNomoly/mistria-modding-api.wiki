# API: MMAPI::Display::Hooks::BeforePlayHealVfx

> [[API Reference|API-Reference]] / [[MMAPI::Display|API-MMAPI-Display]]

Registers a callback that runs before the game's `play_heal_vfx` script. Call `ctx.Cancel()` to short-circuit the heal visual effect for this fire, useful when a mod-controlled state (e.g. time-stop) should suppress the vfx without affecting any healing math.

## Syntax

```cpp
MMAPI::Status BeforePlayHealVfx(
    void(*callback)(MMAPI::Display::PlayHealVfxContext&)
);
```

## Context

The callback receives [[MMAPI::Display::PlayHealVfxContext|API-MMAPI-Display-PlayHealVfxContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.Cancel()` | Prevents the heal visual effect from playing for this fire. |

## Parameters

`callback`
: A function called with a mutable [[MMAPI::Display::PlayHealVfxContext|API-MMAPI-Display-PlayHealVfxContext]]. Call `ctx.Cancel()` to prevent the game's `play_heal_vfx` script from running this fire.

## Usage

```cpp
void HandlePlayHealVfx(MMAPI::Display::PlayHealVfxContext& ctx)
{
    if (time_stopped)
        ctx.Cancel();
}

MMAPI::Display::Hooks::BeforePlayHealVfx(HandlePlayHealVfx);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
