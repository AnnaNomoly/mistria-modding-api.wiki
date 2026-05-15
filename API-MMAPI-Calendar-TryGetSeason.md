# API: MMAPI::Calendar::TryGetSeason

> [[API Reference|API-Reference]] / [[MMAPI::Calendar|API-MMAPI-Calendar]]

Gets the current season.

## Syntax

> Enum: [[MMAPI::Calendar::Seasons|API-MMAPI-Calendar-Seasons]]

```cpp
bool TryGetSeason(MMAPI::Calendar::Seasons& season);
```

## Parameters

#### season

Receives the current season when the call succeeds.

## Usage

> Enum: [[MMAPI::Calendar::Seasons|API-MMAPI-Calendar-Seasons]]

```cpp
MMAPI::Calendar::Seasons season;
if (MMAPI::Calendar::TryGetSeason(season))
{
    if (season == MMAPI::Calendar::Seasons::Spring)
    {
        MMAPI::Log::Info("Spring is active.");
    }
}
```

> [!IMPORTANT]
> Requires [[MMAPI::Calendar::Enable|API-MMAPI-Calendar-Enable]] to have been called.

## Return Value

`true` if the season was resolved; otherwise `false`.
