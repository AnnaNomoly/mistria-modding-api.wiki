# API: MMAPI::Game::WindowHasFocus

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Returns whether the game window currently has focus.

## Syntax

```cpp
bool WindowHasFocus();
```

## Usage

Use this before running logic that should only happen while the player is actively focused on the game window.
```cpp
if (MMAPI::Game::WindowHasFocus())
{
    // Run focus-sensitive logic.
}
```

## Return Value

Returns `true` if the game window currently has focus; otherwise, returns `false`.
