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

- [`MMAPI::Calendar::Enable`](API-MMAPI-Calendar-Enable.md)

### Types And Contexts

- [`MMAPI::Calendar::ClockUpdateContext`](API-MMAPI-Calendar-ClockUpdateContext.md)

### Hooks

- [`MMAPI::Calendar::Hooks::AfterClockUpdate`](API-MMAPI-Calendar-Hooks-AfterClockUpdate.md)
- [`MMAPI::Calendar::Hooks::BeforeClockUpdate`](API-MMAPI-Calendar-Hooks-BeforeClockUpdate.md)

### Functions

- [`MMAPI::Calendar::ForEachSeason`](API-MMAPI-Calendar-ForEachSeason.md)
- [`MMAPI::Calendar::ForEachWeekday`](API-MMAPI-Calendar-ForEachWeekday.md)
- [`MMAPI::Calendar::GetUnifiedTime`](API-MMAPI-Calendar-GetUnifiedTime.md)

