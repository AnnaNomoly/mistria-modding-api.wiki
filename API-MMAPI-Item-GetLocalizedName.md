# API: MMAPI::Item::GetLocalizedName

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Gets the localized display name for an item.

## Syntax

```cpp
YYTK::RValue GetLocalizedName(int item_id);
```

## Parameters

#### item_id

The item ID to read.

## Usage

```cpp
YYTK::RValue display_name = MMAPI::Item::GetLocalizedName(item_id);
if (display_name.m_Kind == YYTK::VALUE_STRING)
{
    std::string name = display_name.ToString();
}
```

> [!IMPORTANT]
> Requires [[MMAPI::Text::Enable|API-MMAPI-Text-Enable]] to have been called.

## Return Value

The localized display name as a `YYTK::RValue` string, or undefined if the item or localizer context is unavailable.
