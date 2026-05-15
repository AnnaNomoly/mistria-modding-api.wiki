# API: MMAPI::Game::Hooks::AfterGameActive

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Registers a callback that fires once per session when the game becomes interactive, defined as the first `get_weather@WeatherManager@Weather` script call after a save load. Re-fires on each subsequent save load (cleared on return-to-title alongside other session-scoped Weather state). Mods that resolve localized item or text names should still pair this with `Text::Hooks::AfterLocalizedString` (e.g. set a flag in AfterGameActive, consume it in AfterLocalizedString) so the work runs after at least one localized string has been resolved.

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

The callback type is defined in `<MMAPI/Game.hpp>`.

[[MMAPI::Instance::Hooks::OnObjectCall|API-MMAPI-Instance-Hooks-OnObjectCall]] callbacks start after this hook has fired for the current session.
