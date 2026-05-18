# API: MMAPI::Pet::GetManagement

> [[API Reference|API-Reference]] / [[MMAPI::Pet|API-MMAPI-Pet]]

Gets the pet's current management slot.

## Syntax

```cpp
MMAPI::Pet::Managements GetManagement();
```

## Return Value

The current management slot, or `MMAPI::Pet::Managements::Morning` if the pet data is unavailable.
