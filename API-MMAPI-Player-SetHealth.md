# API: MMAPI::Player::SetHealth

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Sets Ari's current health to the given value.

## Syntax

    void SetHealth(
        int value
    );

## Parameters

#### value

The health value to set.

> [!IMPORTANT]
> Requires [[MMAPI::Player::Enable|API-MMAPI-Player-Enable]] to have been called.

## Return Value

This function does not return a value. If the required context is unavailable, the function returns without changing health.
