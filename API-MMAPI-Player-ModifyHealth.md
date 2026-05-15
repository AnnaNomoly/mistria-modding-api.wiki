# API: MMAPI::Player::ModifyHealth

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Adjusts Ari's current health by the given signed amount.

## Syntax

    void ModifyHealth(
        int value
    );

## Parameters

#### value

The amount to add to Ari's current health. Negative values reduce health.

> [!IMPORTANT]
> Requires [[MMAPI::Player::Enable|API-MMAPI-Player-Enable]] to have been called.

## Return Value

This function does not return a value. If the required context is unavailable, the function returns without changing health.
