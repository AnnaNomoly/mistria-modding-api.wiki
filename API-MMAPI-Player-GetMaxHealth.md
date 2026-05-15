# API: MMAPI::Player::GetMaxHealth

Returns Ari's current maximum health.

## Syntax

    YYTK::RValue GetMaxHealth();

## Parameters

This function has no parameters.

> [!IMPORTANT]
> Requires [`MMAPI::Player::Enable`](API-MMAPI-Player-Enable.md) to have been called.

## Return Value

Ari's current maximum health as a `YYTK::RValue`. If the required context is unavailable, returns an undefined `YYTK::RValue`.
