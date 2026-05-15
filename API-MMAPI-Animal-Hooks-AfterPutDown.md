# API: MMAPI::Animal::Hooks::AfterPutDown

> [[API Reference|API-Reference]] / [[MMAPI::Animal|API-MMAPI-Animal]]

Registers a callback that runs after the player puts an animal down.

## Syntax

```cpp
MMAPI::Status AfterPutDown(
    void(*callback)(YYTK::CInstance* animal)
);
```

## Parameters

`callback`
: A function called with the live player animal instance.

## Usage

```cpp
void HandleAnimalPutDown(YYTK::CInstance* animal)
{
    // React to the put-down (e.g. spawn extra rewards).
}

MMAPI::Animal::Hooks::AfterPutDown(HandleAnimalPutDown);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
