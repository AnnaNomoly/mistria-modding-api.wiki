# API: MMAPI::Schedule::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Schedule|API-MMAPI-Schedule]]

Activates schedule helpers and schedule start/end hooks.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Notes

Enables [[MMAPI::T2|API-MMAPI-T2]] automatically because schedule queries need the T2 context.
