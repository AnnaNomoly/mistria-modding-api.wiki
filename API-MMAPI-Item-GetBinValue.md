# API: MMAPI::Item::GetBinValue

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Gets an item's shipping bin gold value.

## Syntax

```cpp
YYTK::RValue GetBinValue(int item_id);
```

## Parameters

#### item_id

The item ID to read.

## Usage

```cpp
YYTK::RValue bin_value = MMAPI::Item::GetBinValue(item_id);
```

## Return Value

Returns the item's `value.bin` value. Returns an undefined `YYTK::RValue` if the item ID is not found or the item does not define a bin value.
