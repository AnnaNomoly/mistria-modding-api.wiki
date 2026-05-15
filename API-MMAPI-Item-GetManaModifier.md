# API: MMAPI::Item::GetManaModifier

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Gets the mana modifier for an item.

## Syntax

```cpp
YYTK::RValue GetManaModifier(int item_id);
```

## Parameters

#### item_id

The item ID to read.

## Usage

```cpp
YYTK::RValue value = MMAPI::Item::GetManaModifier(item_id);
```

## Return Value

The mana modifier as a `YYTK::RValue`, or an undefined `YYTK::RValue` if the item ID is out of bounds.
