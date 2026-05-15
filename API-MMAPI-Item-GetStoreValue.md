# API: MMAPI::Item::GetStoreValue

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Gets an item's store value.

## Syntax

```cpp
YYTK::RValue GetStoreValue(int item_id);
```

## Parameters

#### item_id

The item ID to read.

## Usage

```cpp
YYTK::RValue store_value = MMAPI::Item::GetStoreValue(item_id);
```

## Return Value

Returns the item's `value.store` value. Returns an undefined `YYTK::RValue` if the item ID is not found or the item does not define a store value.
