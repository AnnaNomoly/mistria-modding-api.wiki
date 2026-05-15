# API: MMAPI::Location::LocationIdToString

> [[API Reference|API-Reference]] / [[MMAPI::Location|API-MMAPI-Location]]

Resolves a `MMAPI::Location::Ids` value to its game-internal name string by wrapping the game's `try_location_id_to_string` script. Uses `nullptr` Self/Other (no calling context required), so this can be called any time after `MMAPI::Initialize` without requiring [[Enable|API-MMAPI-Location-Enable]].

## Syntax

> Enum: [[MMAPI::Location::Ids|API-MMAPI-Location-Ids]]

```cpp
std::string LocationIdToString(MMAPI::Location::Ids location);
```

## Parameters

`location`
: The location to resolve.

## Usage

> Enum: [[MMAPI::Location::Ids|API-MMAPI-Location-Ids]]

```cpp
std::string name = MMAPI::Location::LocationIdToString(MMAPI::Location::Ids::Bathhouse);
// name == "bathhouse"
```

## Return Value

The internal location name (e.g. `"town"`, `"bathhouse"`), or an empty string if the script returned a non-string result (invalid ID or unresolved location).

> [!NOTE]
> For the cheaper array-lookup variant that reads `globalInstance.__location_id__` directly, see `MMAPI::Location::GetInternalName`. `LocationIdToString` invokes the canonical game script and is the right choice when matching the game's exact resolution behavior matters.
