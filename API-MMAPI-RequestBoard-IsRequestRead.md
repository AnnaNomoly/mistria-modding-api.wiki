# API: MMAPI::RequestBoard::IsRequestRead

> [[API Reference|API-Reference]] / [[MMAPI::RequestBoard|API-MMAPI-RequestBoard]]

Returns whether the player has read a request board entry.

## Syntax

```cpp
bool IsRequestRead(const std::string& request_id);
```

## Usage

```cpp
if (MMAPI::RequestBoard::IsRequestRead("request_for_haybale"))
{
    MMAPI::Log::Info("Request has been viewed");
}
```

## Return Value

Returns `true` if the request is marked read by the game; otherwise `false`.

## Notes

This helper reads `globalInstance.__request_board_read_entries.inner` directly and treats values greater than or equal to `1.0` as read. It does not require [[MMAPI::RequestBoard::Enable|API-MMAPI-RequestBoard-Enable]].
