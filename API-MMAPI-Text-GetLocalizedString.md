# API: MMAPI::Text::GetLocalizedString

> [[API Reference|API-Reference]] / [[MMAPI::Text|API-MMAPI-Text]]

Gets a localized string by localization key.

## Syntax

```cpp
YYTK::RValue GetLocalizedString(const std::string& localization_key);
```

## Parameters

#### localization_key

The localization key to resolve.

## Usage

```cpp
YYTK::RValue text = MMAPI::Text::GetLocalizedString("items/food/hot_chocolate/name");
if (text.m_Kind != YYTK::VALUE_UNDEFINED)
{
    std::string display_name = text.ToString();
}
```

> [!IMPORTANT]
> Requires [[MMAPI::Text::Enable|API-MMAPI-Text-Enable]] to have been called.

## Return Value

The localized string as a `YYTK::RValue`, or an undefined `YYTK::RValue` if the required context is unavailable.
