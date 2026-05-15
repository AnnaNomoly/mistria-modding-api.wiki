# API: MMAPI::Weather::IsSunny

> [[API Reference|API-Reference]] / [[MMAPI::Weather|API-MMAPI-Weather]]

Returns whether the current weather should be treated as sunny.

## Syntax

```cpp
bool IsSunny();
```

## Usage

```cpp
if (MMAPI::Weather::IsSunny())
{
    // Current weather is not inclement or heavy inclement.
}
```

## Return Value

Returns `true` when the current weather is anything other than `MMAPI::Weather::Ids::Inclement` or `MMAPI::Weather::Ids::HeavyInclement`.

Returns `false` if the weather context is unavailable or the game returns an unknown weather ID.
