# API: MMAPI::Player::FaceDirContext

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Context passed to [[MMAPI::Player::Hooks::BeforeFaceDir|API-MMAPI-Player-Hooks-BeforeFaceDir]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `double GetDirectionDegrees() const` | Returns the direction the game's face_dir script was called with, in GameMaker degrees (0 = right, 90 = up, 180 = left, 270 = down). |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
