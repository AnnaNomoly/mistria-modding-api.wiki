# API: MMAPI::Weather::Hooks::AfterGetWeather

> [[API Reference|API-Reference]] / [[MMAPI::Weather|API-MMAPI-Weather]]

Registers a callback that runs after the game's WeatherManager get_weather script. Read `ctx.GetWeather()` to see what kind of weather just resolved. Useful for tracking the current weather state without re-calling the script (which would recurse if done from inside `BeforeGetWeather`).

## Syntax

```cpp
MMAPI::Status AfterGetWeather(
    void(*callback)(MMAPI::Weather::AfterGetWeatherContext&)
);
```

## Context

The callback receives [[MMAPI::Weather::AfterGetWeatherContext|API-MMAPI-Weather-AfterGetWeatherContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetWeather()` | Returns the weather enum value the game resolved. Out-of-range values map to `Weather::Ids::Calm`. |
| `ctx.GetRawId()` | Returns the raw weather ID the game produced. |

## Usage

```cpp
MMAPI::Weather::Hooks::AfterGetWeather(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Weather::Enable()`.

## Notes

This hook uses a context struct. The callback receives a mutable [[MMAPI::Weather::AfterGetWeatherContext|API-MMAPI-Weather-AfterGetWeatherContext]] reference.

`MMAPI::Game::Hooks::AfterGameActive` is also driven by the first post-load `get_weather` call. That makes Weather callbacks a poor place to synchronously pull broad Player or room-context state during save-load activation. Prefer later gameplay hooks for GML-backed helpers that may touch room or asset state.
