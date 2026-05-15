# API: MMAPI::Calendar::Weekdays

> [[API Reference|API-Reference]] / [[MMAPI::Calendar|API-MMAPI-Calendar]]

Represents the weekday values used by MMAPI calendar APIs.

## Syntax

```cpp
enum class Weekdays : int
{
    Monday    = 0,
    Tuesday   = 1,
    Wednesday = 2,
    Thursday  = 3,
    Friday    = 4,
    Saturday  = 5,
    Sunday    = 6
};

inline constexpr int WeekdayCount = 7;
```

## Usage

Pass a `Weekdays` value to weekday APIs instead of using the internal numeric ID directly.

> Enum: [[MMAPI::Calendar::Weekdays|API-MMAPI-Calendar-Weekdays]]

```cpp
if (MMAPI::Calendar::IsWeekday(MMAPI::Calendar::Weekdays::Friday))
{
    MMAPI::Log::Info("It is Friday.");
}
```

> [!IMPORTANT]
> The enum is the public API. MMAPI converts each enum value to the corresponding game weekday ID.
