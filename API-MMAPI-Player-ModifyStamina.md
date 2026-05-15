# API: MMAPI::Player::ModifyStamina

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Adjusts Ari's current stamina by the given signed amount.

## Syntax

    void ModifyStamina(
        int value
    );

## Parameters

#### value

The amount to add to Ari's current stamina. Negative values reduce stamina.

> [!IMPORTANT]
> Requires [[MMAPI::Player::Enable|API-MMAPI-Player-Enable]] to have been called.

## Return Value

This function does not return a value. If the required context is unavailable, the function returns without changing stamina.
