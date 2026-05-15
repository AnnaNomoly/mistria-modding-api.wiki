# API: MMAPI::Calendar::IsSeason

> [[API Reference|API-Reference]] / [[MMAPI::Calendar|API-MMAPI-Calendar]]

Returns whether the current season matches a specific season.

## Syntax

> Enum: [[MMAPI::Calendar::Seasons|API-MMAPI-Calendar-Seasons]]

```cpp
bool IsSeason(MMAPI::Calendar::Seasons season);
```

## Parameters

#### season

The season to compare against.

## Usage

> Enum: [[MMAPI::Calendar::Seasons|API-MMAPI-Calendar-Seasons]]

```cpp
if (MMAPI::Calendar::IsSeason(MMAPI::Calendar::Seasons::Fall))
{
    MMAPI::Log::Info("It is fall.");
}
```

> [!IMPORTANT]
> Requires [[MMAPI::Calendar::Enable|API-MMAPI-Calendar-Enable]] to have been called.

## Return Value

`true` if the current season matches `season`; otherwise `false`.
