# API: MMAPI::Item::SetManaModifier

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Sets the mana modifier for an item.

## Syntax

```cpp
void SetManaModifier(int item_id, double mana_modifier);
```

## Parameters

#### item_id

The item ID to modify.

#### mana_modifier

The new mana modifier value.

## Usage

```cpp
MMAPI::Item::SetManaModifier(item_id, 10.0);
```
