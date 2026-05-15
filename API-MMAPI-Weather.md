# API: MMAPI::Weather

Contains helpers and hooks for current weather and room-start weather state.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Weather::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Types

`MMAPI::Weather::Ids` represents the known weather categories. The enum values match the ordered `__weather__` array in the game data.

```cpp
enum class Ids : int
{
    Calm           = 0,
    Inclement      = 1,
    HeavyInclement = 2,
    Special        = 3
};
```

Compare against `Ids` values instead of using the game's internal numeric ID directly.

```cpp
MMAPI::Weather::Ids weather;
if (MMAPI::Weather::TryGetWeather(weather) &&
    weather == MMAPI::Weather::Ids::HeavyInclement)
{
    // Storm or blizzard behavior.
}
```

## Pages

### Setup

- [`MMAPI::Weather::Enable`](API-MMAPI-Weather-Enable.md)

### Types And Contexts

- [`MMAPI::Weather::AfterGetWeatherContext`](API-MMAPI-Weather-AfterGetWeatherContext.md)
- [`MMAPI::Weather::AfterRoomStartContext`](API-MMAPI-Weather-AfterRoomStartContext.md)

### Hooks

- [`MMAPI::Weather::Hooks::AfterGetWeather`](API-MMAPI-Weather-Hooks-AfterGetWeather.md)
- [`MMAPI::Weather::Hooks::AfterRoomStart`](API-MMAPI-Weather-Hooks-AfterRoomStart.md)
- [`MMAPI::Weather::Hooks::BeforeGetWeather`](API-MMAPI-Weather-Hooks-BeforeGetWeather.md)

### Functions

- [`MMAPI::Weather::ForEachId`](API-MMAPI-Weather-ForEachId.md)
- [`MMAPI::Weather::IsSunny`](API-MMAPI-Weather-IsSunny.md)
- [`MMAPI::Weather::IsWeather`](API-MMAPI-Weather-IsWeather.md)
- [`MMAPI::Weather::TryGetWeather`](API-MMAPI-Weather-TryGetWeather.md)

