# API: MMAPI::Calendar::Seasons

> [[API Reference|API-Reference]] / [[MMAPI::Calendar|API-MMAPI-Calendar]]

Represents the season values used by MMAPI calendar APIs.

## Syntax

```cpp
enum class Seasons : int
{
    Spring = 0,
    Summer = 1,
    Fall   = 2,
    Winter = 3
};

inline constexpr int SeasonCount = 4;
```

## Usage

Pass a `Seasons` value to season APIs instead of using the internal numeric ID directly.

> Enum: [[MMAPI::Calendar::Seasons|API-MMAPI-Calendar-Seasons]]

```cpp
if (MMAPI::Calendar::IsSeason(MMAPI::Calendar::Seasons::Winter))
{
    MMAPI::Log::Info("It is winter.");
}
```

> [!IMPORTANT]
> The enum is the public API. MMAPI converts each enum value to the corresponding game season ID.
