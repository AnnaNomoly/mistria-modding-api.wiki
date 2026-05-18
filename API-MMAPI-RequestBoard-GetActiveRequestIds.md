# API: MMAPI::RequestBoard::GetActiveRequestIds

> [[API Reference|API-Reference]] / [[MMAPI::RequestBoard|API-MMAPI-RequestBoard]]

Returns the request IDs currently posted to the request board.

## Syntax

```cpp
std::vector<std::string> GetActiveRequestIds();
```

## Usage

```cpp
for (const std::string& request_id : MMAPI::RequestBoard::GetActiveRequestIds())
{
    MMAPI::Log::Info("Posted request: %s", request_id.c_str());
}
```

## Return Value

Returns active request IDs in board order, or an empty vector if the board has no active requests or has not been populated yet.

## Notes

This helper reads `globalInstance.__request_board` directly and does not require [[MMAPI::RequestBoard::Enable|API-MMAPI-RequestBoard-Enable]].
