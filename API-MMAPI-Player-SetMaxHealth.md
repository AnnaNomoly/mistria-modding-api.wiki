# API: MMAPI::Player::SetMaxHealth

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Sets Ari's maximum health by writing directly to `__ari.base_health`.

## Syntax

    void SetMaxHealth(
        int value
    );

## Parameters

#### value

The new maximum health value.

## Return Value

This function does not return a value. If Ari's current health is greater than the new maximum, current health is clamped to the new maximum.
