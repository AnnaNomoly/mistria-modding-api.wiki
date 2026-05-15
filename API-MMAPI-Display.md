# API: MMAPI::Display

Contains hooks for display resize, HUD visibility, GUI drawing, and sprite drawing.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Display::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [`MMAPI::Display::Enable`](API-MMAPI-Display-Enable.md)

### Types And Contexts

- [`MMAPI::Display::DisplayResizeContext`](API-MMAPI-Display-DisplayResizeContext.md)
- [`MMAPI::Display::HudShouldShowContext`](API-MMAPI-Display-HudShouldShowContext.md)
- [`MMAPI::Display::PlayHealVfxContext`](API-MMAPI-Display-PlayHealVfxContext.md)
- [`MMAPI::Display::VertigoDrawWithColorContext`](API-MMAPI-Display-VertigoDrawWithColorContext.md)

### Hooks

- [`MMAPI::Display::Hooks::AfterDisplayResize`](API-MMAPI-Display-Hooks-AfterDisplayResize.md)
- [`MMAPI::Display::Hooks::AfterDrawGui`](API-MMAPI-Display-Hooks-AfterDrawGui.md)
- [`MMAPI::Display::Hooks::AfterHudShouldShow`](API-MMAPI-Display-Hooks-AfterHudShouldShow.md)
- [`MMAPI::Display::Hooks::BeforePlayHealVfx`](API-MMAPI-Display-Hooks-BeforePlayHealVfx.md)
- [`MMAPI::Display::Hooks::BeforeVertigoDrawWithColor`](API-MMAPI-Display-Hooks-BeforeVertigoDrawWithColor.md)

