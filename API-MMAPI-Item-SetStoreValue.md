# API: MMAPI::Item::SetStoreValue

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Sets an item's store value.

## Syntax

```cpp
void SetStoreValue(
    int item_id,
    int store_value
);
```

## Parameters

#### item_id

The item ID to modify.

#### store_value

The new store value.

## Usage

```cpp
MMAPI::Item::SetStoreValue(item_id, 5000);
```

## Return Value

This function does not return a value. If the item ID is not found or the item does not define a `value` struct, it returns without changing anything.
