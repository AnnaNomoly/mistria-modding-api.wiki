# API: MMAPI::Pet::GetJob

> [[API Reference|API-Reference]] / [[MMAPI::Pet|API-MMAPI-Pet]]

Gets the pet's assigned job.

## Syntax

```cpp
MMAPI::Pet::Jobs GetJob();
```

## Return Value

The assigned job, or `MMAPI::Pet::Jobs::None` if the pet data is unavailable.
