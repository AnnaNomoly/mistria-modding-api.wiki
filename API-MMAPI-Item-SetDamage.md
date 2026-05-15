# API: MMAPI::Item::SetDamage

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Sets the damage value for an item.

## Syntax

```cpp
void SetDamage(
    int    item_id,
    double damage
);
```

## Parameters

#### item_id

The item ID to modify.

#### damage

The new damage value.

## Usage

```cpp
MMAPI::Item::SetDamage(item_id, 25.0);
```

## Return Value

This function does not return a value. If the item ID is not found, it returns without changing anything.
