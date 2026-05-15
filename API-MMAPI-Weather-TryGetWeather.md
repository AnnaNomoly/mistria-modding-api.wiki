# API: MMAPI::Weather::TryGetWeather

> [[API Reference|API-Reference]] / [[MMAPI::Weather|API-MMAPI-Weather]]

Gets the current weather from the game's WeatherManager.

## Syntax

> Enum: [[MMAPI::Weather::Ids|API-MMAPI-Weather-Ids]]

```cpp
bool TryGetWeather(MMAPI::Weather::Ids& weather);
```

## Parameters

#### weather

Receives the current weather when the call succeeds.

## Usage

> Enum: [[MMAPI::Weather::Ids|API-MMAPI-Weather-Ids]]

```cpp
MMAPI::Weather::Ids weather;
if (MMAPI::Weather::TryGetWeather(weather))
{
    if (weather == MMAPI::Weather::Ids::Inclement ||
        weather == MMAPI::Weather::Ids::HeavyInclement)
    {
        // Rain, snow, storms, or blizzards.
    }
}
```

> [!IMPORTANT]
> Requires [[MMAPI::Weather::Enable|API-MMAPI-Weather-Enable]] to have been called.

## Return Value

`true` if the current weather was resolved; `false` if the required context is unavailable or the game returns an unknown weather ID.
