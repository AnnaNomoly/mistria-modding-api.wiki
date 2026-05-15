# API: MMAPI::Player::ModifyRenown

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Adjusts Ari's current renown by the given signed amount.

## Syntax

```cpp
void ModifyRenown(int value);
```

## Parameters

#### value

The amount to add to Ari's current renown. Negative values reduce renown.

## Usage

```cpp
MMAPI::Player::ModifyRenown(10);
MMAPI::Player::ModifyRenown(-1);
```

> [!IMPORTANT]
> Requires [[MMAPI::Player::Enable|API-MMAPI-Player-Enable]] to have been called.

## Return Value

This function does not return a value. If the required context is unavailable, the function returns without changing renown.
