# API: MMAPI::Dates::Hooks::BeforeRunDate

> [[API Reference|API-Reference]] / [[MMAPI::Dates|API-MMAPI-Dates]]

Registers a callback that runs before `run_date`.

## Syntax

```cpp
MMAPI::Status BeforeRunDate(void(*callback)(MMAPI::Dates::BeforeRunDateContext&));
```

## Usage

```cpp
void BeforeDate(MMAPI::Dates::BeforeRunDateContext& ctx)
{
    MMAPI::Log::Info("Starting date id %d", ctx.GetDateId());
}

MMAPI::Dates::Hooks::BeforeRunDate(BeforeDate);
```

## Notes

This hook enables [[MMAPI::Dates|API-MMAPI-Dates]] automatically.
