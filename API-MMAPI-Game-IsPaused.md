# API: MMAPI::Game::IsPaused

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Returns whether the game is currently paused.

## Syntax

```cpp
bool IsPaused();
```

## Usage

Use this before running gameplay automation from object callbacks.
```cpp
if (!MMAPI::Game::IsPaused())
{
    // Run gameplay logic.
}
```

## Return Value

Returns `true` if `global_instance.__pause_status` is greater than zero. Returns `false` if the game is not paused or MMAPI has not been initialized with a global instance.
