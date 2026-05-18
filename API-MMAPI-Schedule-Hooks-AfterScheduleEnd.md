# API: MMAPI::Schedule::Hooks::AfterScheduleEnd

> [[API Reference|API-Reference]] / [[MMAPI::Schedule|API-MMAPI-Schedule]]

Registers a callback that runs after a schedule ends.

## Syntax

```cpp
MMAPI::Status AfterScheduleEnd(void(*callback)(MMAPI::Schedule::AfterScheduleEndContext&));
```

## Notes

This hook enables [[MMAPI::Schedule|API-MMAPI-Schedule]] automatically.
