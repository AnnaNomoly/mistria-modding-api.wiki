# API: MMAPI::Item::GetLocalizationKey

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Gets the localization key for an item's display name.

## Syntax

```cpp
YYTK::RValue GetLocalizationKey(int item_id);
```

## Parameters

#### item_id

The item ID to read.

## Usage

```cpp
YYTK::RValue key = MMAPI::Item::GetLocalizationKey(item_id);
if (key.m_Kind == YYTK::VALUE_STRING)
{
    YYTK::RValue display_name = MMAPI::Text::GetLocalizedString(key.ToString());
}
```

> [!TIP]
> If you need the resolved display name directly, use [[MMAPI::Item::GetLocalizedName|API-MMAPI-Item-GetLocalizedName]], it combines this lookup with localization in one call.

## Return Value

The localization key as a `YYTK::RValue` string, or undefined if the item ID is out of bounds.
