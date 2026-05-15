# API: MMAPI::Location::IsIndoors

> [[API Reference|API-Reference]] / [[MMAPI::Location|API-MMAPI-Location]]

Returns whether a location is marked as indoors.

## Syntax

> Enum: [[MMAPI::Location::Ids|API-MMAPI-Location-Ids]]

```cpp
bool IsIndoors(MMAPI::Location::Ids location);
```

## Parameters

#### location

The location to check.

## Usage

> Enum: [[MMAPI::Location::Ids|API-MMAPI-Location-Ids]]

```cpp
if (MMAPI::Location::IsIndoors(MMAPI::Location::Ids::Inn))
{
    MMAPI::Log::Info("The inn is indoors.");
}
```

## Return Value

`true` if the location is marked as indoors in `globalInstance.__locations`; otherwise `false`.
