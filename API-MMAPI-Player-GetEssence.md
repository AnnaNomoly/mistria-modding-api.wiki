# API: MMAPI::Player::GetEssence

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Returns Ari's current essence.

## Syntax

```cpp
YYTK::RValue GetEssence();
```

## Usage

```cpp
YYTK::RValue essence = MMAPI::Player::GetEssence();
if (essence.m_Kind != YYTK::VALUE_UNDEFINED)
{
    int current_essence = static_cast<int>(essence.ToInt64());
}
```

> [!IMPORTANT]
> Requires [[MMAPI::Player::Enable|API-MMAPI-Player-Enable]] to have been called.

## Return Value

Returns Ari's current essence as a `YYTK::RValue`. Returns an undefined `YYTK::RValue` if the required context is unavailable.
