# API: MMAPI::Schedule

NPC schedule query helpers and schedule start/end hooks.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Schedule::Enable()` before using schedule helpers or hooks. The module depends on [[MMAPI::T2|API-MMAPI-T2]] for the latched T2 calling context used by schedule queries.

## Pages

### Setup

- [[MMAPI::Schedule::Enable|API-MMAPI-Schedule-Enable]]

### Types And Contexts

- [[MMAPI::Schedule::AfterScheduleEndContext|API-MMAPI-Schedule-AfterScheduleEndContext]]
- [[MMAPI::Schedule::BeforeScheduleStartContext|API-MMAPI-Schedule-BeforeScheduleStartContext]]

### Hooks

- [[MMAPI::Schedule::Hooks::AfterScheduleEnd|API-MMAPI-Schedule-Hooks-AfterScheduleEnd]]
- [[MMAPI::Schedule::Hooks::BeforeScheduleStart|API-MMAPI-Schedule-Hooks-BeforeScheduleStart]]

### Functions

- [[MMAPI::Schedule::GetCurrentAction|API-MMAPI-Schedule-GetCurrentAction]]
- [[MMAPI::Schedule::GetCurrentDestination|API-MMAPI-Schedule-GetCurrentDestination]]
- [[MMAPI::Schedule::GetCurrentSchedule|API-MMAPI-Schedule-GetCurrentSchedule]]
- [[MMAPI::Schedule::HasArrivedAtDestination|API-MMAPI-Schedule-HasArrivedAtDestination]]
- [[MMAPI::Schedule::ListScheduleNames|API-MMAPI-Schedule-ListScheduleNames]]
