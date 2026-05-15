# API: MMAPI::Location::AfterGoToRoomContext

> [[API Reference|API-Reference]] / [[MMAPI::Location|API-MMAPI-Location]]

Context passed to [[MMAPI::Location::Hooks::AfterGoToRoom|API-MMAPI-Location-Hooks-AfterGoToRoom]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `std::string_view GetRoomName() const` | Returns the GM room name the game just transitioned to, such as `rm_town` or a dungeon room name. Empty if MMAPI could not resolve it. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
