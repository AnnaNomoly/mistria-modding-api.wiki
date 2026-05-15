# API: MMAPI::Player::GetMoveSpeed

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Returns Ari's current movement speed.

## Syntax

```cpp
YYTK::RValue GetMoveSpeed();
```

## Usage

```cpp
YYTK::RValue speed = MMAPI::Player::GetMoveSpeed();
if (speed.m_Kind != YYTK::VALUE_UNDEFINED)
{
    double move_speed = speed.ToDouble();
}
```

> [!IMPORTANT]
> Requires [[MMAPI::Player::Enable|API-MMAPI-Player-Enable]] to have been called.

## Return Value

Returns Ari's current movement speed as a `YYTK::RValue`. Returns an undefined `YYTK::RValue` if the required context is unavailable.
