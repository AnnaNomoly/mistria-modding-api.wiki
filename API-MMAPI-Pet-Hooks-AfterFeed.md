# API: MMAPI::Pet::Hooks::AfterFeed

> [[API Reference|API-Reference]] / [[MMAPI::Pet|API-MMAPI-Pet]]

Registers a callback that runs after the pet has been fed.

## Syntax

```cpp
MMAPI::Status AfterFeed(void(*callback)());
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
