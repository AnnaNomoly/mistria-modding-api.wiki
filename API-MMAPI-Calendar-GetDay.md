# API: MMAPI::Calendar::GetDay

> [[API Reference|API-Reference]] / [[MMAPI::Calendar|API-MMAPI-Calendar]]

Gets the current 1-indexed day of the month.

## Syntax

```cpp
YYTK::RValue GetDay();
```

## Usage

```cpp
YYTK::RValue day = MMAPI::Calendar::GetDay();
if (day.m_Kind != YYTK::VALUE_UNDEFINED)
{
    int day_of_month = static_cast<int>(day.ToInt64());
}
```

> [!IMPORTANT]
> Requires [[MMAPI::Calendar::Enable|API-MMAPI-Calendar-Enable]] to have been called.

## Return Value

The current day of the month from `1` to `28` as a `YYTK::RValue`, or an undefined `YYTK::RValue` if the required Calendar context is unavailable.
