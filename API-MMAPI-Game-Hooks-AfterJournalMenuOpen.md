# API: MMAPI::Game::Hooks::AfterJournalMenuOpen

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Registers a callback that runs after the journal menu's initialization script.

## Syntax

```cpp
MMAPI::Status AfterJournalMenuOpen(void(*callback)());
```

## Parameters

`callback`
: A function called after the journal menu finishes opening.

## Usage

```cpp
void HandleJournalMenuOpen()
{
    // React to the journal menu opening.
}

MMAPI::Game::Hooks::AfterJournalMenuOpen(HandleJournalMenuOpen);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
