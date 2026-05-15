# API: MMAPI::Recipe::SetComponentCount

> [[API Reference|API-Reference]] / [[MMAPI::Recipe|API-MMAPI-Recipe]]

Sets the required count for a recipe component.

## Syntax

```cpp
void SetComponentCount(
    int    item_id,
    size_t component_index,
    int    count
);
```

## Parameters

#### item_id

The item ID whose recipe should be modified.

#### component_index

The index of the recipe component to modify.

#### count

The new required component count.

## Usage

```cpp
YYTK::RValue item_id = MMAPI::Item::GetIdFromInternalName("trail_mix");
if (item_id.m_Kind != YYTK::VALUE_UNDEFINED)
{
    MMAPI::Recipe::SetComponentCount(static_cast<int>(item_id.ToInt64()), 0, 3);
}
```

## Return Value

This function does not return a value.
