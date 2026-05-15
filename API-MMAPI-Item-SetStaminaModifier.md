# API: MMAPI::Item::SetStaminaModifier

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Sets the stamina modifier for an item.

## Syntax

```cpp
void SetStaminaModifier(
    int    item_id,
    double stamina_modifier
);
```

## Parameters

#### item_id

The item ID to modify.

#### stamina_modifier

The new stamina modifier value.

## Usage

```cpp
MMAPI::Item::SetStaminaModifier(1234, 25.0);
```

## Return Value

This function does not return a value. If the item ID is not found, it returns without changing anything.
