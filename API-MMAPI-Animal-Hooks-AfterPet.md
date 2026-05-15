# API: MMAPI::Animal::Hooks::AfterPet

> [[API Reference|API-Reference]] / [[MMAPI::Animal|API-MMAPI-Animal]]

Registers a callback that runs after the player pets an animal.

## Syntax

```cpp
MMAPI::Status AfterPet(
    void(*callback)(YYTK::CInstance* animal)
);
```

## Parameters

`callback`
: A function called with the live player animal instance.

## Usage

```cpp
void HandleAnimalPet(YYTK::CInstance* animal)
{
    // React to the pet event.
}

MMAPI::Animal::Hooks::AfterPet(HandleAnimalPet);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
