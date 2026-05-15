# API: MMAPI::Item::HasBeenAcquired

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Returns true if Ari has acquired the item before.

## Syntax

```cpp
bool HasBeenAcquired(int item_id);
```

## Parameters

#### item_id

The item ID to check.

## Usage

```cpp
if (MMAPI::Item::HasBeenAcquired(item_id))
{
    // Ari has acquired this item before.
}
```

## Return Value

Returns `true` if the item has been acquired. Returns `false` if the item ID is out of bounds or the item has not been acquired.
