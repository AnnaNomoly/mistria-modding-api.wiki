# API: MMAPI::Schedule::Hooks::BeforeScheduleStart

> [[API Reference|API-Reference]] / [[MMAPI::Schedule|API-MMAPI-Schedule]]

Registers a callback that runs before a schedule starts.

## Syntax

```cpp
MMAPI::Status BeforeScheduleStart(void(*callback)(MMAPI::Schedule::BeforeScheduleStartContext&));
```

## Notes

This hook enables [[MMAPI::Schedule|API-MMAPI-Schedule]] automatically.
