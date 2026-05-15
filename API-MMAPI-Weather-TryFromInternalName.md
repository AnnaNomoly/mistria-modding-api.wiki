# API: MMAPI::Weather::TryFromInternalName

> [[API Reference|API-Reference]] / [[MMAPI::Weather|API-MMAPI-Weather]]

Resolves a weather ID from its game-internal name.

## Syntax

> Enum: [[MMAPI::Weather::Ids|API-MMAPI-Weather-Ids]]

```cpp
std::optional<MMAPI::Weather::Ids> TryFromInternalName(
    const std::string& internal_name
);
```

## Parameters

#### internal_name

The game-internal weather name.

## Usage

```cpp
auto weather = MMAPI::Weather::TryFromInternalName("heavy_inclement");
if (weather)
{
    MMAPI::Log::Info("Resolved weather ID: %d", static_cast<int>(*weather));
}
```

## Return Value

The matching `Ids` value, or `std::nullopt` if no weather matches.
