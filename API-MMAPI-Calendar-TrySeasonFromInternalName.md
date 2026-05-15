# API: MMAPI::Calendar::TrySeasonFromInternalName

> [[API Reference|API-Reference]] / [[MMAPI::Calendar|API-MMAPI-Calendar]]

Resolves a season from its game-internal name.

## Syntax

> Enum: [[MMAPI::Calendar::Seasons|API-MMAPI-Calendar-Seasons]]

```cpp
std::optional<MMAPI::Calendar::Seasons> TrySeasonFromInternalName(
    const std::string& internal_name
);
```

## Parameters

#### internal_name

The game-internal season name, such as `"spring"`, `"summer"`, `"fall"`, or `"winter"`.

## Usage

```cpp
auto season = MMAPI::Calendar::TrySeasonFromInternalName("winter");
if (season && MMAPI::Calendar::IsSeason(*season))
{
    MMAPI::Log::Info("It is winter.");
}
```

## Return Value

The matching `Seasons` value, or `std::nullopt` if no season matches.
