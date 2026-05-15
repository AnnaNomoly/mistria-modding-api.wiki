# API: MMAPI::Item::HasTag

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Returns true if an item has the given tag.

## Syntax

```cpp
bool HasTag(
    int                item_id,
    const std::string& tag
);
```

## Parameters

#### item_id

The item ID to check.

#### tag

The item tag to look for.

## Usage

```cpp
if (MMAPI::Item::HasTag(item_id, "archaeology"))
{
    // Item is tagged as archaeology.
}
```

## Return Value

Returns `true` if the item has the tag. Returns `false` if the item ID is not found, the item has no tags, or the tag is not present.
