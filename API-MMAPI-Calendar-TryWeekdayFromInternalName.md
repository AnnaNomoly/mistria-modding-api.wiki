# API: MMAPI::Calendar::TryWeekdayFromInternalName

> [[API Reference|API-Reference]] / [[MMAPI::Calendar|API-MMAPI-Calendar]]

Resolves a weekday from its game-internal name.

## Syntax

> Enum: [[MMAPI::Calendar::Weekdays|API-MMAPI-Calendar-Weekdays]]

```cpp
std::optional<MMAPI::Calendar::Weekdays> TryWeekdayFromInternalName(
    const std::string& internal_name
);
```

## Parameters

#### internal_name

The game-internal weekday name, such as `"monday"` or `"friday"`. Matching is case-sensitive.

## Usage

```cpp
auto weekday = MMAPI::Calendar::TryWeekdayFromInternalName("sunday");
if (weekday && MMAPI::Calendar::IsWeekday(*weekday))
{
    MMAPI::Log::Info("It is Sunday.");
}
```

## Return Value

The matching `Weekdays` value, or `std::nullopt` if no weekday matches.
