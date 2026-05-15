# API: MMAPI::Game::Hooks::AfterEndDay

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Registers a callback that runs after the game's end_day script.

## Syntax

```cpp
MMAPI::Status AfterEndDay(void(*callback)());
```

## Parameters

`callback`
: A function called after the game's end_day script runs.

## Usage

```cpp
void HandleEndDay()
{
    // React to the day having ended.
}

MMAPI::Game::Hooks::AfterEndDay(HandleEndDay);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
