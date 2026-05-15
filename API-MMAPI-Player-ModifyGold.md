# API: MMAPI::Player::ModifyGold

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Adjusts Ari's current gold by the given signed amount.

## Syntax

```cpp
void ModifyGold(int value);
```

## Parameters

#### value

The amount to add to Ari's current gold. Negative values reduce gold.

## Usage

```cpp
MMAPI::Player::ModifyGold(250);
MMAPI::Player::ModifyGold(-50);
```

> [!IMPORTANT]
> Requires [[MMAPI::Player::Enable|API-MMAPI-Player-Enable]] to have been called.

## Return Value

This function does not return a value. If the required context is unavailable, the function returns without changing gold.
