# API: MMAPI::Player::GetHeldItemId

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Returns the `item_id` of Ari's currently held item.

## Syntax

```cpp
YYTK::RValue GetHeldItemId();
```

## Parameters

This function has no parameters.

## Usage

```cpp
YYTK::RValue held_item_id = MMAPI::Player::GetHeldItemId();
if (held_item_id.m_Kind != YYTK::VALUE_UNDEFINED)
{
    int item_id = static_cast<int>(held_item_id.ToInt64());
}
```

> [!IMPORTANT]
> Requires [[MMAPI::Player::Enable|API-MMAPI-Player-Enable]] to have been called.

## Return Value

The held item ID as a `YYTK::RValue`. If no item is held or the required context is unavailable, returns an undefined `YYTK::RValue`.
