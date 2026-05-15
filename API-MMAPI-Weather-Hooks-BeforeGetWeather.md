# API: MMAPI::Weather::Hooks::BeforeGetWeather

> [[API Reference|API-Reference]] / [[MMAPI::Weather|API-MMAPI-Weather]]

Registers a callback that runs before the game's `WeatherManager.get_weather` script.

## Syntax

```cpp
MMAPI::Status BeforeGetWeather(void(*callback)());
```

## Parameters

`callback`
: A function called before the original `get_weather` script runs.

## Usage

`get_weather` runs continuously during gameplay but never on the title screen, so the first invocation after returning from the title screen is a reliable signal that the save has loaded and the game is active. This is the standard pattern for tracking "game is active" state.

```cpp
static bool game_is_active = false;

void HandleGetWeather()
{
    if (!game_is_active)
        game_is_active = true;
}

MMAPI::Weather::Hooks::BeforeGetWeather(HandleGetWeather);
```

Pair with [[Game::Hooks::BeforeSetupMainScreen|API-MMAPI-Game-Hooks-BeforeSetupMainScreen]] to reset the flag when the player returns to the title screen.

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
