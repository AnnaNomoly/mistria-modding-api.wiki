# API: MMAPI::Item::GetItemData

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Gets item definition data from the game's `__item_data` table.

## Syntax

```cpp
YYTK::RValue GetItemData();
YYTK::RValue GetItemData(int item_id);
```

## Parameters

#### item_id

The item ID to read.

## Usage

```cpp
YYTK::RValue item = MMAPI::Item::GetItemData(item_id);
if (item.m_Kind != YYTK::VALUE_UNDEFINED)
{
    YYTK::RValue recipe_key = item.GetMember("recipe_key");
}
```

## Return Value

Without an argument, returns the full item data collection. With an item ID, returns that item's struct, or an undefined `YYTK::RValue` if the ID is out of bounds.
