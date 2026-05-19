# API: MMAPI::Game::Hooks::AfterGameActive

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Registers a callback that fires once per session when MMAPI observes the game-active boundary, defined as the first `get_weather@WeatherManager@Weather` script call after a save load. Re-fires on each subsequent save load (cleared on return-to-title alongside other session-scoped Weather state).

This is an early boundary signal, not a guarantee that every game subsystem is fully settled.

## Syntax

```cpp
MMAPI::Status AfterGameActive(void(*callback)());
```

## Usage

```cpp
MMAPI::Game::Hooks::AfterGameActive(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Game::Enable()`.

## Notes

This hook does not use a context struct. The callback is parameterless: `void OnCallback()`.

[[MMAPI::Instance::Hooks::OnObjectCall|API-MMAPI-Instance-Hooks-OnObjectCall]] callbacks start after this hook has fired for the current session.

> [!WARNING]
> Avoid calling arbitrary room-context or Player GML-backed helpers synchronously inside `AfterGameActive`. The callback fires during the first post-load weather resolution, and some game data can still be settling at that exact boundary. Helpers whose underlying GML touches room or asset state can crash the runner with failures such as `asset_has_tags(undefined, ...)`.
>
> For work that needs fully normal gameplay state, defer until a later gameplay hook such as room start, object callbacks, player action hooks, or another domain-specific hook that fires during regular play. For localized item or text names, set a flag here and consume it in [[MMAPI::Text::Hooks::AfterLocalizedString|API-MMAPI-Text-Hooks-AfterLocalizedString]] so the work runs after at least one localized string has been resolved.
