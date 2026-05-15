# API: MMAPI::Input::TakePressContext

> [[API Reference|API-Reference]] / [[MMAPI::Input|API-MMAPI-Input]]

Context passed to [[MMAPI::Input::Hooks::AfterTakePress|API-MMAPI-Input-Hooks-AfterTakePress]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `MMAPI::Input::Actions GetAction() const` | Returns the action the game's take_press is evaluating. |
| `bool GetResult() const` | Returns whether the input was reported as pressed this frame, as computed by the game. |
| `void SetResult(bool pressed)` | Overrides whether the game considers the input pressed. Set false to swallow the press. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
