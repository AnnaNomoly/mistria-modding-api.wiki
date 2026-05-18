# API: MMAPI::RequestBoard::AfterAcceptRequestContext

> [[API Reference|API-Reference]] / [[MMAPI::RequestBoard|API-MMAPI-RequestBoard]]

Context passed to [[MMAPI::RequestBoard::Hooks::AfterAcceptRequest|API-MMAPI-RequestBoard-Hooks-AfterAcceptRequest]] callbacks.

## Methods

```cpp
std::string_view GetRequestId() const;
```

Returns the request ID that was accepted.

## Usage

```cpp
void OnAfterAcceptRequest(MMAPI::RequestBoard::AfterAcceptRequestContext& ctx)
{
    MMAPI::Log::Info("Accepted request: %s", std::string(ctx.GetRequestId()).c_str());
}
```
