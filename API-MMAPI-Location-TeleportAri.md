# API: MMAPI::Location::TeleportAri

> [[API Reference|API-Reference]] / [[MMAPI::Location|API-MMAPI-Location]]

Teleports Ari to the given location at the specified coordinates.

## Syntax

> Enum: [[MMAPI::Location::Ids|API-MMAPI-Location-Ids]]

```cpp
void TeleportAri(
    MMAPI::Location::Ids location,
    int              x,
    int              y
);
```

## Parameters

#### location

The target location. Use one of the values from `MMAPI::Location::Ids`.

#### x

The X coordinate within the target room where Ari should be placed.

#### y

The Y coordinate within the target room where Ari should be placed.

## Usage

Use the `MMAPI::Location::Ids` enum instead of passing a raw location ID.
> Enum: [[MMAPI::Location::Ids|API-MMAPI-Location-Ids]]

```cpp
MMAPI::Location::TeleportAri(
    MMAPI::Location::Ids::Town,
    320,
    180
);
```
> [!TIP]
> See [[MMAPI::Location::Ids|API-MMAPI-Location-Ids]] for the full list of supported locations.

> [!IMPORTANT]
> Requires [[MMAPI::Location::Enable|API-MMAPI-Location-Enable]] to have been called.

## Return Value

This function does not return a value. If the required context is unavailable, the function returns without teleporting Ari.
