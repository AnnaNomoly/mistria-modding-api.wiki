# API: MMAPI::Item::GetRenownValue

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Gets an item's renown value.

## Syntax

```cpp
YYTK::RValue GetRenownValue(int item_id);
```

## Parameters

#### item_id

The item ID to read.

## Usage

```cpp
YYTK::RValue renown_value = MMAPI::Item::GetRenownValue(item_id);
```

## Return Value

Returns the item's `value.renown` value. Returns an undefined `YYTK::RValue` if the item ID is not found or the item does not define a renown value.
