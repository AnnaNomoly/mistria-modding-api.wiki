# API: MMAPI::Player::GetHealth

Returns Ari's current health.

## Syntax

    YYTK::RValue GetHealth();

## Parameters

This function has no parameters.

> [!IMPORTANT]
> Requires [`MMAPI::Player::Enable`](API-MMAPI-Player-Enable.md) to have been called.

## Return Value

Ari's current health as a `YYTK::RValue`. If the required context is unavailable, returns an undefined `YYTK::RValue`.
