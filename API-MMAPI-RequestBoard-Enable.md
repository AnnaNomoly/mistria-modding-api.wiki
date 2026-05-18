# API: MMAPI::RequestBoard::Enable

> [[API Reference|API-Reference]] / [[MMAPI::RequestBoard|API-MMAPI-RequestBoard]]

Activates request board helpers and connects request accept hooks to quest-start handling.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

```cpp
MMAPI::RequestBoard::Enable();
```

## Return Value

Returns `MMAPI::Status::Success` when the module is enabled, or a failure status if its dependency setup fails.

## Notes

`Enable()` also enables [[MMAPI::Quest|API-MMAPI-Quest]]. Request acceptance is detected from fresh quest starts, then filtered through [[MMAPI::RequestBoard::HasEntry|API-MMAPI-RequestBoard-HasEntry]] so only request-board-defined quests fire request hooks.

Read-only helpers such as [[MMAPI::RequestBoard::GetActiveRequestIds|API-MMAPI-RequestBoard-GetActiveRequestIds]] can be used without calling `Enable()`.
