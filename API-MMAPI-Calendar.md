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

### Hooks

- [[MMAPI::Calendar::Hooks::AfterClockUpdate|API-MMAPI-Calendar-Hooks-AfterClockUpdate]]
- [[MMAPI::Calendar::Hooks::BeforeClockUpdate|API-MMAPI-Calendar-Hooks-BeforeClockUpdate]]

### Functions

- [[MMAPI::Calendar::ForEachSeason|API-MMAPI-Calendar-ForEachSeason]]
- [[MMAPI::Calendar::ForEachWeekday|API-MMAPI-Calendar-ForEachWeekday]]
- [[MMAPI::Calendar::GetUnifiedTime|API-MMAPI-Calendar-GetUnifiedTime]]

