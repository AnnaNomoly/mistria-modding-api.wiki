# API: MMAPI::Player::GetMana

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Returns Ari's current mana.

## Syntax

```cpp
YYTK::RValue GetMana();
```

## Parameters

This function has no parameters.

## Usage

```cpp
YYTK::RValue mana = MMAPI::Player::GetMana();
```

> [!IMPORTANT]
> Requires [[MMAPI::Player::Enable|API-MMAPI-Player-Enable]] to have been called.

## Return Value

Ari's current mana as a `YYTK::RValue`. If the required context is unavailable, returns an undefined `YYTK::RValue`.
