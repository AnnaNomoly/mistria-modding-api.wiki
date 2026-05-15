# API: MMAPI::Weather::IsWeather

> [[API Reference|API-Reference]] / [[MMAPI::Weather|API-MMAPI-Weather]]

Returns whether the current weather matches the requested weather type.

## Syntax

```cpp
bool IsWeather(
    MMAPI::Weather::Ids weather
);
```

## Parameters

#### weather

The weather type to compare against the current weather.

## Usage

```cpp
if (MMAPI::Weather::IsWeather(MMAPI::Weather::Ids::HeavyInclement))
{
    // Storm or blizzard behavior.
}
```

## Return Value

Returns `true` if the current weather matches `weather`.

Returns `false` if the weather context is unavailable, the game returns an unknown weather ID, or the current weather does not match.
