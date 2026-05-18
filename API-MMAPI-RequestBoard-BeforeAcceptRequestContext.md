# API: MMAPI::RequestBoard::BeforeAcceptRequestContext

> [[API Reference|API-Reference]] / [[MMAPI::RequestBoard|API-MMAPI-RequestBoard]]

Context passed to [[MMAPI::RequestBoard::Hooks::BeforeAcceptRequest|API-MMAPI-RequestBoard-Hooks-BeforeAcceptRequest]] callbacks.

## Methods

```cpp
std::string_view GetRequestId() const;
```

Returns the request ID being accepted.

## Usage

```cpp
void OnBeforeAcceptRequest(MMAPI::RequestBoard::BeforeAcceptRequestContext& ctx)
{
    MMAPI::Log::Info("Accepting request: %s", std::string(ctx.GetRequestId()).c_str());
}
```
