# API: MMAPI::Location::IsOutdoors

> [[API Reference|API-Reference]] / [[MMAPI::Location|API-MMAPI-Location]]

Returns whether a location is marked as outdoors.

## Syntax

> Enum: [[MMAPI::Location::Ids|API-MMAPI-Location-Ids]]

```cpp
bool IsOutdoors(MMAPI::Location::Ids location);
```

## Parameters

#### location

The location to check.

## Usage

> Enum: [[MMAPI::Location::Ids|API-MMAPI-Location-Ids]]

```cpp
if (MMAPI::Location::IsOutdoors(MMAPI::Location::Ids::Farm))
{
    MMAPI::Log::Info("The farm is outdoors.");
}
```

## Return Value

`true` if the location is marked as outdoors in `globalInstance.__locations`; otherwise `false`.
