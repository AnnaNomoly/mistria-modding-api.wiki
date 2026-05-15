# API: MMAPI::Game::BeforeErrorContext

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Context passed to [[MMAPI::Game::Hooks::BeforeError|API-MMAPI-Game-Hooks-BeforeError]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `std::string_view GetMessage() const` | Returns the error message the game's `error` script is about to log. |
| `void Cancel()` | Prevents the game's `error` script from running, suppressing this specific error. Use to silence specific game-emitted errors that mods deliberately trigger (e.g. when a probing script call fails in an expected way). |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
