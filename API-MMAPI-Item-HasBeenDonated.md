# API: MMAPI::Item::HasBeenDonated

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Checks whether an item has been donated to the museum.

## Syntax

```cpp
bool HasBeenDonated(int item_id);
```

## Parameters

#### item_id

The item ID to check.

## Usage

```cpp
if (!MMAPI::Item::HasBeenDonated(item_id))
{
    // This item has not been donated yet.
}
```

## Return Value

Returns `true` if the item has been donated. Returns `false` if it has not been donated, or if the item ID is out of bounds.
