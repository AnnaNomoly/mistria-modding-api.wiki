# API: MMAPI::Item::SetBinValue

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Sets an item's shipping bin gold value.

## Syntax

```cpp
void SetBinValue(
    int item_id,
    int bin_value
);
```

## Parameters

#### item_id

The item ID to modify.

#### bin_value

The new shipping bin gold value.

## Usage

```cpp
MMAPI::Item::SetBinValue(item_id, 5000);
```

## Return Value

This function does not return a value. If the item ID is not found or the item does not define a `value` struct, it returns without changing anything.
