# API: MMAPI::Quest::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Quest|API-MMAPI-Quest]]

Activates quest helpers and installs hooks for quest start and completion.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

```cpp
MMAPI::Quest::Enable();
```

## Return Value

Returns `MMAPI::Status::Success` when the module is enabled, or a failure status if its dependency or hook setup fails.

## Notes

`Enable()` also enables [[MMAPI::Game|API-MMAPI-Game]] because quest-start callbacks use [[MMAPI::Game::IsLoadingSave|API-MMAPI-Game-IsLoadingSave]] to suppress save-load replay events.

Read-only helpers such as [[MMAPI::Quest::IsActive|API-MMAPI-Quest-IsActive]] can be used without calling `Enable()`.
