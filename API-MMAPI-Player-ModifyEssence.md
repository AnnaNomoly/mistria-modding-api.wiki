# API: MMAPI::Player::ModifyEssence

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Adjusts Ari's current essence by the given signed amount.

## Syntax

```cpp
void ModifyEssence(int value);
```

## Parameters

#### value

The amount to add to Ari's current essence. Negative values reduce essence.

## Usage

```cpp
MMAPI::Player::ModifyEssence(5);
MMAPI::Player::ModifyEssence(-2);
```

> [!IMPORTANT]
> Requires [[MMAPI::Player::Enable|API-MMAPI-Player-Enable]] to have been called.

## Return Value

This function does not return a value. If the required context is unavailable, the function returns without changing essence.
