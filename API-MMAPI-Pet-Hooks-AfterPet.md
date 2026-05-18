# API: MMAPI::Pet::Hooks::AfterPet

> [[API Reference|API-Reference]] / [[MMAPI::Pet|API-MMAPI-Pet]]

Registers a callback that runs after the player pats the pet.

## Syntax

```cpp
MMAPI::Status AfterPet(void(*callback)());
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
