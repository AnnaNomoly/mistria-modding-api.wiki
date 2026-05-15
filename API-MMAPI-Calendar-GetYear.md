# API: MMAPI::Calendar::GetYear

> [[API Reference|API-Reference]] / [[MMAPI::Calendar|API-MMAPI-Calendar]]

Gets the current 1-indexed calendar year.

## Syntax

```cpp
YYTK::RValue GetYear();
```

## Usage

```cpp
YYTK::RValue year = MMAPI::Calendar::GetYear();
if (year.m_Kind != YYTK::VALUE_UNDEFINED)
{
    int current_year = static_cast<int>(year.ToInt64());
}
```

> [!IMPORTANT]
> Requires [[MMAPI::Calendar::Enable|API-MMAPI-Calendar-Enable]] to have been called.

## Return Value

The current calendar year as a `YYTK::RValue`, or an undefined `YYTK::RValue` if the required Calendar context is unavailable.
