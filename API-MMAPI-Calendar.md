# API: MMAPI::Calendar

Contains helpers and hooks for date, season, weekday, and clock state.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Calendar::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [[MMAPI::Calendar::Enable|API-MMAPI-Calendar-Enable]]

### Types And Contexts

- [[MMAPI::Calendar::ClockUpdateContext|API-MMAPI-Calendar-ClockUpdateContext]]
- [[MMAPI::Calendar::Seasons|API-MMAPI-Calendar-Seasons]]
- [[MMAPI::Calendar::Weekdays|API-MMAPI-Calendar-Weekdays]]

### Hooks

- [[MMAPI::Calendar::Hooks::AfterClockUpdate|API-MMAPI-Calendar-Hooks-AfterClockUpdate]]
- [[MMAPI::Calendar::Hooks::BeforeClockUpdate|API-MMAPI-Calendar-Hooks-BeforeClockUpdate]]

### Functions

- [[MMAPI::Calendar::ForEachSeason|API-MMAPI-Calendar-ForEachSeason]]
- [[MMAPI::Calendar::ForEachWeekday|API-MMAPI-Calendar-ForEachWeekday]]
- [[MMAPI::Calendar::GetCurrentTimeInSeconds|API-MMAPI-Calendar-GetCurrentTimeInSeconds]]
- [[MMAPI::Calendar::GetDay|API-MMAPI-Calendar-GetDay]]
- [[MMAPI::Calendar::GetUnifiedTime|API-MMAPI-Calendar-GetUnifiedTime]]
- [[MMAPI::Calendar::GetYear|API-MMAPI-Calendar-GetYear]]
- [[MMAPI::Calendar::IsDay|API-MMAPI-Calendar-IsDay]]
- [[MMAPI::Calendar::IsInTimeRange|API-MMAPI-Calendar-IsInTimeRange]]
- [[MMAPI::Calendar::IsNight|API-MMAPI-Calendar-IsNight]]
- [[MMAPI::Calendar::IsSeason|API-MMAPI-Calendar-IsSeason]]
- [[MMAPI::Calendar::IsWeekday|API-MMAPI-Calendar-IsWeekday]]
- [[MMAPI::Calendar::TryGetSeason|API-MMAPI-Calendar-TryGetSeason]]
- [[MMAPI::Calendar::TryGetWeekday|API-MMAPI-Calendar-TryGetWeekday]]
- [[MMAPI::Calendar::TrySeasonFromInternalName|API-MMAPI-Calendar-TrySeasonFromInternalName]]
- [[MMAPI::Calendar::TryWeekdayFromInternalName|API-MMAPI-Calendar-TryWeekdayFromInternalName]]

