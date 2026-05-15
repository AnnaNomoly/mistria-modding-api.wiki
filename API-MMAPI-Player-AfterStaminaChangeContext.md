# API: MMAPI::Player::AfterStaminaChangeContext

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Context passed to [[MMAPI::Player::Hooks::AfterStaminaChange|API-MMAPI-Player-Hooks-AfterStaminaChange]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `double GetAmount() const` | Returns the stamina change amount the game's modify_stamina script saw (post any BeforeStaminaChange mutations). Useful as a "did stamina actually get consumed?" signal, if a BeforeStaminaChange callback zeroed the amount, this returns 0, otherwise the live applied value. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
