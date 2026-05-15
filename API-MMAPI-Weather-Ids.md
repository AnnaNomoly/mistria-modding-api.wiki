# API: MMAPI::Weather::Ids

> [[API Reference|API-Reference]] / [[MMAPI::Weather|API-MMAPI-Weather]]

Represents the known Fields of Mistria weather IDs.

## Syntax

```cpp
enum class Ids : int
{
    Calm           = 0,
    Inclement      = 1,
    HeavyInclement = 2
};

inline constexpr int IdCount = 3;
```

## Values

| Enum Value | Game ID | Meaning |
| ---------- | ------- | ------- |
| `Calm` | `0` | Clear or calm weather. |
| `Inclement` | `1` | Rain or snow style weather. |
| `HeavyInclement` | `2` | Storm or blizzard style weather. |

## Usage

> Enum: [[MMAPI::Weather::Ids|API-MMAPI-Weather-Ids]]

```cpp
if (MMAPI::Weather::IsWeather(MMAPI::Weather::Ids::HeavyInclement))
{
    MMAPI::Log::Info("Heavy weather is active.");
}
```

> [!IMPORTANT]
> The enum is the public API. MMAPI converts each enum value to the corresponding internal weather ID when calling the game.
