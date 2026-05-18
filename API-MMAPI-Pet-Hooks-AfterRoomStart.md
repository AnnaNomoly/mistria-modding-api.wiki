# API: MMAPI::Pet::Hooks::AfterRoomStart

> [[API Reference|API-Reference]] / [[MMAPI::Pet|API-MMAPI-Pet]]

Registers a callback that runs after `pet_on_room_start`, when the pet is set up at the start of a room.

## Syntax

```cpp
MMAPI::Status AfterRoomStart(void(*callback)());
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
