# API: MMAPI::Location::IsCurrentLocationIndoors

> [[API Reference|API-Reference]] / [[MMAPI::Location|API-MMAPI-Location]]

Returns whether Ari's current location is marked as indoors.

## Syntax

```cpp
bool IsCurrentLocationIndoors();
```

## Usage

```cpp
if (MMAPI::Location::IsCurrentLocationIndoors())
{
    MMAPI::Log::Info("Ari is inside.");
}
```

## Return Value

`true` if the current location is known and marked as indoors; otherwise `false`.
