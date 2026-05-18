# API: MMAPI::Calendar::Hooks::BeforeClockUpdate

> [[API Reference|API-Reference]] / [[MMAPI::Calendar|API-MMAPI-Calendar]]

Registers a callback that runs before the game's `update@Clock@Clock` script. Use this for per-tick state preparation that must complete before the clock advances.

## Syntax

```cpp
MMAPI::Status BeforeClockUpdate(void(*callback)());
```

## Parameters

`callback`
: A parameterless function called before each clock update. To read the pre-original time, call `MMAPI::Calendar::GetCurrentTimeInSeconds()` from inside the callback (or read `globalInstance.__clock.time` directly).

## Usage

```cpp
void HandleBeforeClockUpdate()
{
    // Prep state that the original clock update will consume.
}

MMAPI::Calendar::Hooks::BeforeClockUpdate(HandleBeforeClockUpdate);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
