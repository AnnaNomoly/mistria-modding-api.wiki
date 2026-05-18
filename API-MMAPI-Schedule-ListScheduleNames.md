# API: MMAPI::Schedule::ListScheduleNames

> [[API Reference|API-Reference]] / [[MMAPI::Schedule|API-MMAPI-Schedule]]

Returns all registered schedule names.

## Syntax

```cpp
std::vector<std::string> ListScheduleNames();
```

## Notes

Returns an empty vector if the T2 context is not available or the schedule-name script cannot be resolved.
