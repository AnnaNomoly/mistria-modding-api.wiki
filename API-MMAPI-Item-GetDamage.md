# API: MMAPI::Item::GetDamage

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Gets the damage value for an item.

## Syntax

```cpp
YYTK::RValue GetDamage(int item_id);
```

## Parameters

#### item_id

The item ID to look up.

## Usage

```cpp
YYTK::RValue damage = MMAPI::Item::GetDamage(item_id);
```

## Return Value

Returns the item's `damage` value. Returns an undefined `YYTK::RValue` if the item ID is not found.
