# API: MMAPI::Player::GetStamina

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Gets Ari's current stamina.

## Syntax

```cpp
YYTK::RValue GetStamina();
```

## Usage

```cpp
YYTK::RValue stamina = MMAPI::Player::GetStamina();
if (stamina.m_Kind != YYTK::VALUE_UNDEFINED)
{
    MMAPI::Log::Info("Stamina: %.2f", stamina.ToDouble());
}
```

> [!IMPORTANT]
> Requires [[MMAPI::Player::Enable|API-MMAPI-Player-Enable]] to have been called.

## Return Value

Ari's current stamina as a `YYTK::RValue`, or an undefined `YYTK::RValue` if the required context is unavailable.

## Notes

Use this from normal gameplay timing, such as Player hooks, room hooks, object callbacks, or other hooks that fire after the load transition has settled. Avoid calling it synchronously inside [[MMAPI::Game::Hooks::AfterGameActive|API-MMAPI-Game-Hooks-AfterGameActive]], because that boundary can still be too early for GML scripts that touch room or asset state.
