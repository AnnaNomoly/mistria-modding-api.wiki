# API: MMAPI::Game::Hooks::AfterStoreMenuClose

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Registers a callback that runs after the store menu's close script.

## Syntax

```cpp
MMAPI::Status AfterStoreMenuClose(void(*callback)());
```

## Parameters

`callback`
: A function called after the store menu finishes closing.

## Usage

```cpp
void HandleStoreMenuClose()
{
    // React to the store menu closing.
}

MMAPI::Game::Hooks::AfterStoreMenuClose(HandleStoreMenuClose);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
