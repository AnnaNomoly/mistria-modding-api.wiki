# API: MMAPI::RequestBoard::HasEntry

> [[API Reference|API-Reference]] / [[MMAPI::RequestBoard|API-MMAPI-RequestBoard]]

Returns whether a request ID is defined in the request board entries table.

## Syntax

```cpp
bool HasEntry(const std::string& request_id);
```

## Usage

```cpp
if (MMAPI::RequestBoard::HasEntry("request_for_haybale"))
{
    MMAPI::Log::Info("Known request board entry");
}
```

## Return Value

Returns `true` if `request_id` exists in `globalInstance.__request_board_entries`; otherwise `false`.

## Notes

This helper does not require [[MMAPI::RequestBoard::Enable|API-MMAPI-RequestBoard-Enable]].
