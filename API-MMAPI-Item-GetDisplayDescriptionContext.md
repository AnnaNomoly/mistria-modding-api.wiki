# API: MMAPI::Item::GetDisplayDescriptionContext

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Context passed to [[MMAPI::Item::Hooks::AfterGetDisplayDescription|API-MMAPI-Item-Hooks-AfterGetDisplayDescription]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `YYTK::CInstance* GetSelf() const` | The live item the description was resolved for. |
| `int GetItemId() const` | The item_id read from the live item struct, or -1 if Self is null or the struct lacks an `item_id` member. |
| `std::string_view GetResolved() const` | The localized description the game's get_display_description script produced. |
| `void SetResolved(std::string resolved)` | Overrides the description the game receives, e.g. to prepend "Recently Eaten: 3". |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
