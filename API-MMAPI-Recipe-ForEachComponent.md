# API: MMAPI::Recipe::ForEachComponent

> [[API Reference|API-Reference]] / [[MMAPI::Recipe|API-MMAPI-Recipe]]

Invokes a callback for each component in an item's recipe.

## Syntax

```cpp
template <typename Fn>
void ForEachComponent(int item_id, Fn fn);
```

## Parameters

#### item_id

The item ID whose recipe should be inspected.

#### fn

A callable invoked for each component struct in the recipe.

## Usage

```cpp
MMAPI::Recipe::ForEachComponent(item_id, [](YYTK::RValue component)
{
    YYTK::RValue count = component.GetMember("count");
});
```

## Notes

This is a no-op if the item has no recipe or the recipe has no components buffer.
