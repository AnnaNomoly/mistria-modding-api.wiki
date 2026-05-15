# API: MMAPI::Player::AfterHealthChangeContext

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Context passed to [[MMAPI::Player::Hooks::AfterHealthChange|API-MMAPI-Player-Hooks-AfterHealthChange]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `double GetAmount() const` | Returns the health change amount the game's modify_health script saw (post any BeforeHealthChange mutations). Negative values are damage; positive values are healing. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
