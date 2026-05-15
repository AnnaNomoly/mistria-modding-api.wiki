# API: MMAPI::Item::GetInternalName

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Gets the internal item name for an item.

## Syntax

```cpp
YYTK::RValue GetInternalName(int item_id);
```

## Parameters

#### item_id

The item ID to look up.

## Usage

```cpp
YYTK::RValue internal_name = MMAPI::Item::GetInternalName(1234);

if (internal_name.m_Kind != YYTK::VALUE_UNDEFINED)
{
	std::string name = internal_name.ToString();
}
```

## Return Value

Returns the item's internal `recipe_key` value. Returns an undefined `YYTK::RValue` if the item ID is not found.
