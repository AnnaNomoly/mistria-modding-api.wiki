# API: MMAPI::Item::GetStaminaModifier

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Gets the stamina modifier for an item.

## Syntax

```cpp
YYTK::RValue GetStaminaModifier(int item_id);
```

## Parameters

#### item_id

The item ID to look up.

## Usage

```cpp
YYTK::RValue stamina_modifier = MMAPI::Item::GetStaminaModifier(1234);
```

## Return Value

Returns the item's `stamina_modifier` value. Returns an undefined `YYTK::RValue` if the item ID is not found.
