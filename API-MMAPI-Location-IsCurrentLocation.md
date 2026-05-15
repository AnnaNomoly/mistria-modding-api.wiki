# API: MMAPI::Location::IsCurrentLocation

> [[API Reference|API-Reference]] / [[MMAPI::Location|API-MMAPI-Location]]

Returns whether Ari's current location matches a specific location.

## Syntax

```cpp
bool IsCurrentLocation(MMAPI::Location::Ids location);
```

## Parameters

#### location

The location to compare against.

## Usage

```cpp
if (MMAPI::Location::IsCurrentLocation(MMAPI::Location::Ids::Town))
{
    MMAPI::Log::Info("Ari is in town.");
}
```

## Return Value

`true` if the current location matches `location`; otherwise `false`.
