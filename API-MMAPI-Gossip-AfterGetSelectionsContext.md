# API: MMAPI::Gossip::AfterGetSelectionsContext

> [[API Reference|API-Reference]] / [[MMAPI::Gossip|API-MMAPI-Gossip]]

Context passed to [[MMAPI::Gossip::Hooks::AfterGetSelections|API-MMAPI-Gossip-Hooks-AfterGetSelections]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `YYTK::RValue GetSelections() const` | The gossip selections array the game's `get_gossip_selections` script produced. A raw GM array, use the YYTK module interface's `GetArraySize` / `GetArrayEntry` to iterate. |
| `size_t Count() const` | Returns the number of selections currently in the array, or 0 if the array is unavailable. |
| `void Clear()` | Replaces the selections array with an empty one. Use this to suppress gossip for this fire. The game falls through to play the "no_gossip" conversation when the array is empty, which mods can intercept via `Text::Hooks::BeforePlayConversation` to substitute custom text. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
