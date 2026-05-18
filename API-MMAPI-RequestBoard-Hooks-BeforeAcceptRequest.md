# API: MMAPI::RequestBoard::Hooks::BeforeAcceptRequest

> [[API Reference|API-Reference]] / [[MMAPI::RequestBoard|API-MMAPI-RequestBoard]]

Registers a callback for request-board request acceptance.

## Syntax

```cpp
MMAPI::Status BeforeAcceptRequest(void(*callback)(MMAPI::RequestBoard::BeforeAcceptRequestContext&));
```

## Usage

```cpp
void OnBeforeAcceptRequest(MMAPI::RequestBoard::BeforeAcceptRequestContext& ctx)
{
    MMAPI::Log::Info("Request accepted: %s", std::string(ctx.GetRequestId()).c_str());
}

MMAPI::RequestBoard::Hooks::BeforeAcceptRequest(OnBeforeAcceptRequest);
```

## Return Value

Returns `MMAPI::Status::Success` when the callback is registered, `MMAPI::Status::AlreadyRegistered` if a callback is already registered, or another failure status if setup fails.

## Notes

This hook enables [[MMAPI::RequestBoard|API-MMAPI-RequestBoard]] automatically.

Request accept events are driven by fresh quest-start events and filtered to request-board entries. Because the current implementation receives the event after the quest-start trampoline has run, `BeforeAcceptRequest` cannot cancel or modify acceptance, and it currently fires at the same point as [[MMAPI::RequestBoard::Hooks::AfterAcceptRequest|API-MMAPI-RequestBoard-Hooks-AfterAcceptRequest]].

Save-load replay is suppressed by [[MMAPI::Quest|API-MMAPI-Quest]], so already-accepted requests are not reported again when a save loads.
