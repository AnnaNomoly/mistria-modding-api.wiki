# API: MMAPI::Location::IsCurrentLocationOutdoors

> [[API Reference|API-Reference]] / [[MMAPI::Location|API-MMAPI-Location]]

Returns whether Ari's current location is marked as outdoors.

## Syntax

```cpp
bool IsCurrentLocationOutdoors();
```

## Usage

```cpp
if (MMAPI::Location::IsCurrentLocationOutdoors())
{
    MMAPI::Log::Info("Ari is outside.");
}
```

## Return Value

`true` if the current location is known and marked as outdoors; otherwise `false`.
