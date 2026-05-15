# API: MMAPI::Engine::WindowHasFocus

> [[API Reference|API-Reference]] / [[MMAPI::Engine|API-MMAPI-Engine]]

Returns whether the game window currently has focus.

## Syntax

```cpp
bool WindowHasFocus();
```

## Usage

```cpp
if (!MMAPI::Engine::WindowHasFocus())
{
    return;
}
```

## Return Value

`true` if the game window has focus; otherwise `false`.
