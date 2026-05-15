# API: MMAPI::Item::GetIdFromInternalName

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Gets an item ID from an internal item name.

## Syntax

```cpp
YYTK::RValue GetIdFromInternalName(std::string internal_name);
```

## Parameters

#### internal_name

The internal item name, such as an item's `recipe_key`.

## Usage

```cpp
YYTK::RValue item_id = MMAPI::Item::GetIdFromInternalName("survival_rations");
```

## Return Value

Returns the item ID as a `YYTK::RValue`. Returns an undefined `YYTK::RValue` if the item is not found.
