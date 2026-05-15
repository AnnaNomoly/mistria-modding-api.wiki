# API: MMAPI::Item::GetDisplayNameContext

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Context passed to [[MMAPI::Item::Hooks::AfterGetDisplayName|API-MMAPI-Item-Hooks-AfterGetDisplayName]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `YYTK::CInstance* GetSelf() const` | The live item the display name was resolved for. |
| `int GetItemId() const` | The item_id read from the live item struct, or -1 if Self is null or the struct lacks an `item_id` member. |
| `std::string_view GetResolved() const` | The localized display name the game's get_display_name script produced. |
| `void SetResolved(std::string resolved)` | Overrides the display name the game receives, e.g. to append a "Penalty: 30%" tag. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
