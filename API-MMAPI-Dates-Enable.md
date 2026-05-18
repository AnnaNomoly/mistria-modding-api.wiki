# API: MMAPI::Dates::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Dates|API-MMAPI-Dates]]

Activates date overrides and date run hooks.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Notes

Installs hooks for outfit selection, Ari eligibility, NPC/date eligibility, `can_go_on_dates`, and `run_date`. Override setters and [[MMAPI::Dates::Start|API-MMAPI-Dates-Start]] require this module to be enabled.
