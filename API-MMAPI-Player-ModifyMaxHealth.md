# API: MMAPI::Player::ModifyMaxHealth

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Adjusts Ari's maximum health by the given signed amount.

## Syntax

    YYTK::RValue ModifyMaxHealth(
        int value
    );

## Parameters

#### value

The amount to add to Ari's maximum health. Negative values reduce the maximum.

## Return Value

The resulting maximum health value as a `YYTK::RValue`. This function writes directly to `__ari.base_health` and does not clamp current health.
