# API: MMAPI::Calendar::GetUnifiedTime

> [[API Reference|API-Reference]] / [[MMAPI::Calendar|API-MMAPI-Calendar]]

Gets the current unified game time from the Calendar script context.

Unified time is the game timestamp used by systems such as status effect start and finish values.

## Syntax

```cpp
YYTK::RValue GetUnifiedTime();
```

## Usage

```cpp
YYTK::RValue unified_time = MMAPI::Calendar::GetUnifiedTime();
if (unified_time.m_Kind != YYTK::VALUE_UNDEFINED)
{
    int start = static_cast<int>(unified_time.ToInt64());
}
```

> [!IMPORTANT]
> Requires [[MMAPI::Calendar::Enable|API-MMAPI-Calendar-Enable]] to have been called.

## Return Value

The current unified time as a `YYTK::RValue`, or an undefined `YYTK::RValue` if the required context is unavailable.
