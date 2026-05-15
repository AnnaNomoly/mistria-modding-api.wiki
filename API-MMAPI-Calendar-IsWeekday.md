# API: MMAPI::Calendar::IsWeekday

> [[API Reference|API-Reference]] / [[MMAPI::Calendar|API-MMAPI-Calendar]]

Returns whether the current weekday matches a specific weekday.

## Syntax

```cpp
bool IsWeekday(MMAPI::Calendar::Weekdays weekday);
```

## Parameters

#### weekday

The weekday to compare against.

## Usage

```cpp
if (MMAPI::Calendar::IsWeekday(MMAPI::Calendar::Weekdays::Monday))
{
    MMAPI::Log::Info("A new week has started.");
}
```

> [!IMPORTANT]
> Requires [[MMAPI::Calendar::Enable|API-MMAPI-Calendar-Enable]] to have been called.

## Return Value

`true` if the current weekday matches `weekday`; otherwise `false`.
