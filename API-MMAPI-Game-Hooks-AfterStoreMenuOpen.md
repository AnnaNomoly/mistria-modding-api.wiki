# API: MMAPI::Game::Hooks::AfterStoreMenuOpen

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Registers a callback that runs after the store menu's initialization script.

## Syntax

```cpp
MMAPI::Status AfterStoreMenuOpen(void(*callback)());
```

## Parameters

`callback`
: A function called after the store menu finishes opening.

## Usage

```cpp
void HandleStoreMenuOpen()
{
    // React to the store menu opening.
}

MMAPI::Game::Hooks::AfterStoreMenuOpen(HandleStoreMenuOpen);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
