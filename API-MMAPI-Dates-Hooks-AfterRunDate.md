# API: MMAPI::Dates::Hooks::AfterRunDate

> [[API Reference|API-Reference]] / [[MMAPI::Dates|API-MMAPI-Dates]]

Registers a callback that runs after `run_date` returns.

## Syntax

```cpp
MMAPI::Status AfterRunDate(void(*callback)(MMAPI::Dates::AfterRunDateContext&));
```

## Notes

This hook enables [[MMAPI::Dates|API-MMAPI-Dates]] automatically.
