# API: MMAPI::Game::Hooks::BeforeNewDay

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Registers a callback that runs before the game's on_new_day script.

## Syntax

```cpp
MMAPI::Status BeforeNewDay(void(*callback)());
```

## Parameters

`callback`
: A function called before the game's on_new_day script runs.

## Usage

```cpp
void HandleNewDay()
{
    // Reset per-day mod state.
}

MMAPI::Game::Hooks::BeforeNewDay(HandleNewDay);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
