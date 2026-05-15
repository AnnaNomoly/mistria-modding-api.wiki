# API: MMAPI::Location::TryFromInternalName

> [[API Reference|API-Reference]] / [[MMAPI::Location|API-MMAPI-Location]]

Resolves a location ID from its game-internal name.

## Syntax

> Enum: [[MMAPI::Location::Ids|API-MMAPI-Location-Ids]]

```cpp
std::optional<MMAPI::Location::Ids> TryFromInternalName(
    const std::string& internal_name
);
```

## Parameters

#### internal_name

The game-internal location name, such as `"town"` or `"bathhouse"`.

## Usage

```cpp
auto location = MMAPI::Location::TryFromInternalName("town");
if (location)
{
    MMAPI::Location::TeleportAri(*location, 320, 180);
}
```

> [!IMPORTANT]
> Requires [[MMAPI::Location::Enable|API-MMAPI-Location-Enable]] to have been called.

## Return Value

The matching `Ids` value, or `std::nullopt` if no location matches.
