# API: MMAPI::Player::BeforeHealthChangeContext

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Context passed to [[MMAPI::Player::Hooks::BeforeHealthChange|API-MMAPI-Player-Hooks-BeforeHealthChange]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `double GetAmount() const` | Returns the health change amount. Negative values are damage; positive values are healing. |
| `void SetAmount(double amount)` | Overrides the health change amount passed to the game. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
