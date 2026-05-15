# API: MMAPI::Display::HudShouldShowContext

> [[API Reference|API-Reference]] / [[MMAPI::Display|API-MMAPI-Display]]

Context passed to [[MMAPI::Display::Hooks::AfterHudShouldShow|API-MMAPI-Display-Hooks-AfterHudShouldShow]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `bool GetResult() const` | Returns the hud-visibility result the game computed. True if the HUD should render. |
| `void SetResult(bool result)` | Overrides whether the HUD renders this fire. Call SetResult(false) to hide the HUD. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
