# API: MMAPI::Pet::Hooks::OnTimeUpdate

> [[API Reference|API-Reference]] / [[MMAPI::Pet|API-MMAPI-Pet]]

Registers a callback that runs after `pet_update_at_time`.

## Syntax

```cpp
MMAPI::Status OnTimeUpdate(void(*callback)());
```

## Notes

This fires on scheduling ticks that advance the pet's management slot or job state.

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
