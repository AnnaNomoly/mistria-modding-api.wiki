# API: MMAPI::Recipe::SetComponentDuration

> [[API Reference|API-Reference]] / [[MMAPI::Recipe|API-MMAPI-Recipe]]

Sets the crafting duration for a recipe component.

## Syntax

```cpp
void SetComponentDuration(
    int    item_id,
    size_t component_index,
    int    duration
);
```

## Parameters

#### item_id

The item ID whose recipe should be modified.

#### component_index

The index of the recipe component to modify.

#### duration

The new component duration value.

## Usage

```cpp
YYTK::RValue item_id = MMAPI::Item::GetIdFromInternalName("trail_mix");
if (item_id.m_Kind != YYTK::VALUE_UNDEFINED)
{
    MMAPI::Recipe::SetComponentDuration(static_cast<int>(item_id.ToInt64()), 1, 20);
}
```

## Return Value

This function does not return a value.
