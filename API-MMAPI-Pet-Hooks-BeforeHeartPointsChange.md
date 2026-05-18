# API: MMAPI::Pet::Hooks::BeforeHeartPointsChange

> [[API Reference|API-Reference]] / [[MMAPI::Pet|API-MMAPI-Pet]]

Registers a callback that runs before the game applies a heart-point delta to the pet.

## Syntax

```cpp
MMAPI::Status BeforeHeartPointsChange(
    void(*callback)(MMAPI::Pet::HeartPointsChangedContext&)
);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
