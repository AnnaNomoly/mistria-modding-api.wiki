# API: MMAPI::Player::GetMaxHealth

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Returns Ari's current maximum health.

## Syntax

    YYTK::RValue GetMaxHealth();

## Parameters

This function has no parameters.

> [!IMPORTANT]
> Requires [[MMAPI::Player::Enable|API-MMAPI-Player-Enable]] to have been called.

## Return Value

Ari's current maximum health as a `YYTK::RValue`. If the required context is unavailable, returns an undefined `YYTK::RValue`.

## Notes

Use this from normal gameplay timing, such as Player hooks, room hooks, object callbacks, or other hooks that fire after the load transition has settled. Avoid calling it synchronously inside [[MMAPI::Game::Hooks::AfterGameActive|API-MMAPI-Game-Hooks-AfterGameActive]], because that boundary can still be too early for GML scripts that touch room or asset state.
