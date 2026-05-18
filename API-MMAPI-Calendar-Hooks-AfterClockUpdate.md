# API: MMAPI::Calendar::Hooks::AfterClockUpdate

> [[API Reference|API-Reference]] / [[MMAPI::Calendar|API-MMAPI-Calendar]]

Registers a callback that runs after the game's `update@Clock@Clock` script. The context exposes `GetOldTime()`, the clock time (in seconds) captured between any [[BeforeClockUpdate|API-MMAPI-Calendar-Hooks-BeforeClockUpdate]] callback and the original script, so After-side code can compute the per-tick delta against the current clock value.

## Syntax

```cpp
MMAPI::Status AfterClockUpdate(
    void(*callback)(MMAPI::Calendar::ClockUpdateContext&)
);
```

## Context

The callback receives [[MMAPI::Calendar::ClockUpdateContext|API-MMAPI-Calendar-ClockUpdateContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetOldTime()` | Returns the clock time in seconds captured after any `BeforeClockUpdate` callback and before the game advanced the clock. |

## Parameters

`callback`
: A function called with a [[MMAPI::Calendar::ClockUpdateContext|API-MMAPI-Calendar-ClockUpdateContext]]. Use `ctx.GetOldTime()` to read the pre-update clock time; pair with `MMAPI::Calendar::GetCurrentTimeInSeconds()` for the new value.

## Usage

```cpp
void HandleAfterClockUpdate(MMAPI::Calendar::ClockUpdateContext& ctx)
{
    int64_t old_time   = ctx.GetOldTime();
    int     current    = MMAPI::Calendar::GetCurrentTimeInSeconds();
    int64_t tick_delta = current - old_time;

    // React to the elapsed delta (drive periodic effects, status timers, etc.).
}

MMAPI::Calendar::Hooks::AfterClockUpdate(HandleAfterClockUpdate);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
