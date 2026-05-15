# API: MMAPI::Display::DisplayResizeContext

> [[API Reference|API-Reference]] / [[MMAPI::Display|API-MMAPI-Display]]

Context passed to [[MMAPI::Display::Hooks::AfterDisplayResize|API-MMAPI-Display-Hooks-AfterDisplayResize]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `double GetWindowWidth() const` | Returns the window width in pixels at the moment the resize completed. |
| `double GetWindowHeight() const` | Returns the window height in pixels at the moment the resize completed. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
