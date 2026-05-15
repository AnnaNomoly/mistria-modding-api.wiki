# API: MMAPI::Game::Hooks::AfterJournalMenuClose

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Registers a callback that runs after the journal menu's close script.

## Syntax

```cpp
MMAPI::Status AfterJournalMenuClose(void(*callback)());
```

## Parameters

`callback`
: A function called after the journal menu finishes closing.

## Usage

```cpp
void HandleJournalMenuClose()
{
    // React to the journal menu closing.
}

MMAPI::Game::Hooks::AfterJournalMenuClose(HandleJournalMenuClose);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
