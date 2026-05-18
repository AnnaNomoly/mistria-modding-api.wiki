# API: MMAPI::RequestBoard::Hooks::AfterAcceptRequest

> [[API Reference|API-Reference]] / [[MMAPI::RequestBoard|API-MMAPI-RequestBoard]]

Registers a callback that runs after a request-board-defined quest is accepted.

## Syntax

```cpp
MMAPI::Status AfterAcceptRequest(void(*callback)(MMAPI::RequestBoard::AfterAcceptRequestContext&));
```

## Usage

```cpp
void OnAfterAcceptRequest(MMAPI::RequestBoard::AfterAcceptRequestContext& ctx)
{
    MMAPI::Log::Info("Accepted request: %s", std::string(ctx.GetRequestId()).c_str());
}

MMAPI::RequestBoard::Hooks::AfterAcceptRequest(OnAfterAcceptRequest);
```

## Return Value

Returns `MMAPI::Status::Success` when the callback is registered, `MMAPI::Status::AlreadyRegistered` if a callback is already registered, or another failure status if setup fails.

## Notes

This hook enables [[MMAPI::RequestBoard|API-MMAPI-RequestBoard]] automatically.

Request accept events are driven by fresh quest-start events and filtered to request-board entries. Save-load replay is suppressed by [[MMAPI::Quest|API-MMAPI-Quest]], so already-accepted requests are not reported again when a save loads.
