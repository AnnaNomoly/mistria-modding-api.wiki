# API: MMAPI::Player::BeforeStaminaChangeContext

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Context passed to [[MMAPI::Player::Hooks::BeforeStaminaChange|API-MMAPI-Player-Hooks-BeforeStaminaChange]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `double GetAmount() const` | Returns the stamina change amount. Negative values are costs; positive values are recovery. |
| `void SetAmount(double amount)` | Overrides the stamina change amount passed to the game. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
