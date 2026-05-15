# API: MMAPI::Config::GetValue

> [[API Reference|API-Reference]] / [[MMAPI::Config|API-MMAPI-Config]]

Reads a typed value from a JSON object.

## Syntax

```cpp
template <typename T>
T GetValue(const nlohmann::json& j, const std::string& key, const T& default_value);

template <typename T>
T GetValue(
    const nlohmann::json& j,
    const std::string& key,
    const T& default_value,
    const T& min,
    const T& max
);
```

## Parameters

#### j

The JSON object to read from.

#### key

The key to look up.

#### default_value

The value returned when the key is missing, has the wrong type, or fails validation.

#### min

The minimum accepted value for the ranged overload.

#### max

The maximum accepted value for the ranged overload.

## Usage

```cpp
bool enabled = MMAPI::Config::GetValue(config, "enabled", true);
int multiplier = MMAPI::Config::GetValue(config, "multiplier", 1, 1, 10);
```

## Return Value

Returns the typed value from the JSON object, or `default_value` when the value cannot be used.

## Notes

The ranged overload returns `default_value` when the loaded value is outside `[min, max]`.
