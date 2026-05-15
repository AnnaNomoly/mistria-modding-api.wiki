# API: MMAPI::Player::GetHeldItem

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Returns Ari's currently held item.

## Syntax

```cpp
YYTK::RValue GetHeldItem();
```

## Parameters

This function has no parameters.

## Usage

```cpp
YYTK::RValue held_item = MMAPI::Player::GetHeldItem();
if (held_item.m_Kind != YYTK::VALUE_UNDEFINED)
{
    int item_id = static_cast<int>(held_item.GetMember("item_id").ToInt64());
}
```

> [!IMPORTANT]
> Requires [[MMAPI::Player::Enable|API-MMAPI-Player-Enable]] to have been called.

## Return Value

The held item struct as a `YYTK::RValue`. If the required context is unavailable, returns an undefined `YYTK::RValue`.
