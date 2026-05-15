# API: MMAPI::Weather::AfterGetWeatherContext

> [[API Reference|API-Reference]] / [[MMAPI::Weather|API-MMAPI-Weather]]

Context passed to [[MMAPI::Weather::Hooks::AfterGetWeather|API-MMAPI-Weather-Hooks-AfterGetWeather]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `MMAPI::Weather::Ids GetWeather() const` | Returns the weather kind the game's get_weather script just resolved. Unknown if the raw result was out of the documented range (e.g. a value introduced by a future patch). |
| `int GetRawId() const` | Returns the raw weather id as the script produced it. Useful when a new weather id shows up that isn't in `Weather::Ids` yet. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
