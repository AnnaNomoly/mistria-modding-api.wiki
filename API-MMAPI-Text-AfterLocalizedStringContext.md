# API: MMAPI::Text::AfterLocalizedStringContext

> [[API Reference|API-Reference]] / [[MMAPI::Text|API-MMAPI-Text]]

Context passed to [[MMAPI::Text::Hooks::AfterLocalizedString|API-MMAPI-Text-Hooks-AfterLocalizedString]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `std::string_view GetKey() const` | Returns the localization key the game resolved. This reflects any changes made by `BeforeLocalizedString`. |
| `std::string_view GetResolved() const` | Returns the localized string produced by the game's Localizer. Empty if the result was not a string. |
| `void SetResolved(std::string resolved)` | Replaces the localized string the game receives. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
