# API: MMAPI::Text::PlayTextContext

> [[API Reference|API-Reference]] / [[MMAPI::Text|API-MMAPI-Text]]

Context passed to [[MMAPI::Text::Hooks::BeforePlayText|API-MMAPI-Text-Hooks-BeforePlayText]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `std::string_view GetKey() const` | Returns the textbox localization key the game is about to play. |
| `void SetKey(std::string key)` | Replaces the textbox key before the game processes it. |
| `void Cancel()` | Prevents this textbox line from playing. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
