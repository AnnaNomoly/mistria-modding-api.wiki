# API: MMAPI::Player::AfterShouldDieContext

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Context passed to [[MMAPI::Player::Hooks::AfterShouldDie|API-MMAPI-Player-Hooks-AfterShouldDie]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `bool GetWillDie() const` | Returns the game's verdict, true if Ari is about to die from this hit/event. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
