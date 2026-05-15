# API: MMAPI::Player::MoveSpeedContext

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Context passed to [[MMAPI::Player::Hooks::AfterMoveSpeed|API-MMAPI-Player-Hooks-AfterMoveSpeed]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `double GetResult() const` | Returns the movement speed calculated by the game before any MMAPI modifications. |
| `void AddModifier(double value)` | Adds a signed value to the game's calculated movement speed. Accumulates across multiple callbacks. |
| `void SetOverride(double value)` | Overrides the final movement speed to the given value, ignoring any accumulated modifiers. If multiple callbacks call SetOverride, the last one wins. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
