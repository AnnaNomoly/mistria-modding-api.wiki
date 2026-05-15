# API: MMAPI::Calendar::TryGetWeekday

> [[API Reference|API-Reference]] / [[MMAPI::Calendar|API-MMAPI-Calendar]]

Gets the current weekday.

## Syntax

> Enum: [[MMAPI::Calendar::Weekdays|API-MMAPI-Calendar-Weekdays]]

```cpp
bool TryGetWeekday(MMAPI::Calendar::Weekdays& weekday);
```

## Parameters

#### weekday

Receives the current weekday when the call succeeds.

## Usage

> Enum: [[MMAPI::Calendar::Weekdays|API-MMAPI-Calendar-Weekdays]]

```cpp
MMAPI::Calendar::Weekdays weekday;
if (MMAPI::Calendar::TryGetWeekday(weekday))
{
    if (weekday == MMAPI::Calendar::Weekdays::Saturday)
    {
        MMAPI::Log::Info("Weekend.");
    }
}
```

> [!IMPORTANT]
> Requires [[MMAPI::Calendar::Enable|API-MMAPI-Calendar-Enable]] to have been called.

## Return Value

`true` if the weekday was resolved; otherwise `false`.
