# API: MMAPI::Player::ModifyMana

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Adjusts Ari's current mana.

## Syntax

```cpp
void ModifyMana(int value);
```

## Parameters

#### value

The amount to add to Ari's current mana. Use a negative value to reduce mana.

## Usage

```cpp
MMAPI::Player::ModifyMana(1);
MMAPI::Player::ModifyMana(-1);
```

> [!IMPORTANT]
> Requires [[MMAPI::Player::Enable|API-MMAPI-Player-Enable]] to have been called.

## Return Value

This function does not return a value. If the required context is unavailable, it returns without changing mana.
