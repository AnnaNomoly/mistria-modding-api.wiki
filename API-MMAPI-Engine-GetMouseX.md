# API: MMAPI::Engine::GetMouseX

> [[API Reference|API-Reference]] / [[MMAPI::Engine|API-MMAPI-Engine]]

Gets the mouse's current X position in window pixels.

## Syntax

```cpp
double GetMouseX();
```

## Usage

```cpp
double mouse_x = MMAPI::Engine::GetMouseX();
```

## Return Value

The mouse X position, where `0` is the left edge of the window.
