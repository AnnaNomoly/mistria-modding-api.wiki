# API: MMAPI::Inventory::RemoveItem

> [[API Reference|API-Reference]] / [[MMAPI::Inventory|API-MMAPI-Inventory]]

Removes a quantity of an item from Ari's inventory.

## Syntax

```cpp
void RemoveItem(int item_id, int quantity);
```

## Parameters

#### item_id

The item ID to remove.

#### quantity

The quantity to remove.

## Usage

```cpp
MMAPI::Inventory::RemoveItem(item_id, 5);
```

> [!IMPORTANT]
> Requires [[MMAPI::Inventory::Enable|API-MMAPI-Inventory-Enable]] to have been called.

## Return Value

This function does not return a value. If the required context is unavailable, it silently no-ops.
