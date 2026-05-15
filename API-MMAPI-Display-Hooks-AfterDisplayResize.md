# API: MMAPI::Display::Hooks::AfterDisplayResize

> [[API Reference|API-Reference]] / [[MMAPI::Display|API-MMAPI-Display]]

Registers a callback that runs after the game's `resize_amount@Display@Display` script. Use this to refresh any cached UI layout that depends on the window dimensions.

## Syntax

```cpp
MMAPI::Status AfterDisplayResize(
    void(*callback)(MMAPI::Display::DisplayResizeContext&)
);
```

## Context

The callback receives [[MMAPI::Display::DisplayResizeContext|API-MMAPI-Display-DisplayResizeContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetWindowWidth()` | Returns the window width in pixels after the resize. |
| `ctx.GetWindowHeight()` | Returns the window height in pixels after the resize. |

## Parameters

`callback`
: A function called with a [[MMAPI::Display::DisplayResizeContext|API-MMAPI-Display-DisplayResizeContext]]. Use `ctx.GetWindowWidth()` and `ctx.GetWindowHeight()` to read the post-resize dimensions in pixels.

## Usage

```cpp
static double cached_window_width  = 0.0;
static double cached_window_height = 0.0;

void HandleDisplayResize(MMAPI::Display::DisplayResizeContext& ctx)
{
    cached_window_width  = ctx.GetWindowWidth();
    cached_window_height = ctx.GetWindowHeight();
    // Rebuild any layout that depends on the window size.
}

MMAPI::Display::Hooks::AfterDisplayResize(HandleDisplayResize);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
