# API: MMAPI::Item::GetHealthModifier

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Gets the health modifier for an item.

## Syntax

```cpp
YYTK::RValue GetHealthModifier(int item_id);
```

## Parameters

#### item_id

The item ID to read.

## Usage

```cpp
YYTK::RValue value = MMAPI::Item::GetHealthModifier(item_id);
```

## Return Value

The health modifier as a `YYTK::RValue`, or an undefined `YYTK::RValue` if the item ID is out of bounds.
