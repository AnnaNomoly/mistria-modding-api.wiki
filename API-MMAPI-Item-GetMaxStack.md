# API: MMAPI::Item::GetMaxStack

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Gets the maximum stack size for an item.

## Syntax

```cpp
YYTK::RValue GetMaxStack(int item_id);
```

## Parameters

#### item_id

The item ID to look up.

## Usage

```cpp
YYTK::RValue max_stack = MMAPI::Item::GetMaxStack(1234);

if (max_stack.m_Kind != YYTK::VALUE_UNDEFINED)
{
	int stack_size = static_cast<int>(max_stack.ToInt64());
}
```

## Return Value

Returns the item's `max_stack` value. Returns an undefined `YYTK::RValue` if the item ID is not found.
