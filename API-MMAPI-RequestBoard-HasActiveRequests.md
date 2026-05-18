# API: MMAPI::RequestBoard::HasActiveRequests

> [[API Reference|API-Reference]] / [[MMAPI::RequestBoard|API-MMAPI-RequestBoard]]

Returns whether the request board currently has any posted requests.

## Syntax

```cpp
bool HasActiveRequests();
```

## Usage

```cpp
if (MMAPI::RequestBoard::HasActiveRequests())
{
    MMAPI::Log::Info("The request board has active requests");
}
```

## Return Value

Returns `true` if the board's active request count is greater than zero; otherwise `false`.

## Notes

This helper does not require [[MMAPI::RequestBoard::Enable|API-MMAPI-RequestBoard-Enable]].
