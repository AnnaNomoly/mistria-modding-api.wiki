# API: MMAPI::Item::SetHealthModifier

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Sets the health modifier for an item.

## Syntax

```cpp
void SetHealthModifier(int item_id, double health_modifier);
```

## Parameters

#### item_id

The item ID to modify.

#### health_modifier

The new health modifier value.

## Usage

```cpp
MMAPI::Item::SetHealthModifier(item_id, 20.0);
```
