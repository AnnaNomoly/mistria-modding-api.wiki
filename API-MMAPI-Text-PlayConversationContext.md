# API: MMAPI::Text::PlayConversationContext

> [[API Reference|API-Reference]] / [[MMAPI::Text|API-MMAPI-Text]]

Context passed to [[MMAPI::Text::Hooks::BeforePlayConversation|API-MMAPI-Text-Hooks-BeforePlayConversation]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `std::string_view GetKey() const` | Returns the conversation localization key the game is about to play. |
| `void SetKey(std::string key)` | Replaces the conversation key before the game processes it. |
| `void Cancel()` | Prevents this conversation from playing. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
