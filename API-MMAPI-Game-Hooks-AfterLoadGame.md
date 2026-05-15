# API: MMAPI::Game::Hooks::AfterLoadGame

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Registers a callback that runs after the game's `load_game` script.

## Syntax

```cpp
MMAPI::Status AfterLoadGame(void(*callback)());
```

## Parameters

`callback`
: A function called after the game's `load_game` script runs.

## Usage

```cpp
void HandleLoadGame()
{
    // Re-load mod state from the save.
}

MMAPI::Game::Hooks::AfterLoadGame(HandleLoadGame);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
