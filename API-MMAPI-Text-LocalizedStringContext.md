# API: MMAPI::Text::LocalizedStringContext

> [[API Reference|API-Reference]] / [[MMAPI::Text|API-MMAPI-Text]]

Context passed to [[MMAPI::Text::Hooks::BeforeLocalizedString|API-MMAPI-Text-Hooks-BeforeLocalizedString]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `std::string_view GetKey() const` | Returns the localization key the game is about to resolve. |
| `void SetKey(std::string key)` | Replaces the localization key before the game resolves it. |

## Usage

```cpp
void ReplaceNearbyPrompt(MMAPI::Text::LocalizedStringContext& text)
{
    if (text.GetKey() == "misc_local/crystal_ball")
        text.SetKey("misc_local/Mods/Example/interact");
}
```

## Notes

MMAPI creates this context before calling your callback.
