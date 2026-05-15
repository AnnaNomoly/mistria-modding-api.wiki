# API: MMAPI::Inventory::CountItem

> [[API Reference|API-Reference]] / [[MMAPI::Inventory|API-MMAPI-Inventory]]

Counts how many of an item Ari currently has in inventory.

## Syntax

```cpp
YYTK::RValue CountItem(int item_id);
```

## Parameters

#### item_id

The item ID to count.

## Usage

```cpp
YYTK::RValue count = MMAPI::Inventory::CountItem(item_id);
if (count.m_Kind != YYTK::VALUE_UNDEFINED)
{
    int total = static_cast<int>(count.ToInt64());
}
```

> [!IMPORTANT]
> Requires [[MMAPI::Inventory::Enable|API-MMAPI-Inventory-Enable]] to have been called.

## Return Value

The count as a `YYTK::RValue`, or an undefined `YYTK::RValue` if the required context is unavailable.
