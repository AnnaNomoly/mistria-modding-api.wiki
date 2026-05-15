# API: MMAPI::Player::Tool

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Represents Ari's tool action kinds.

## Syntax

```cpp
enum class Tool : int
{
    Hoe         = 0,
    Axe         = 1,
    PickAxe     = 2,
    Shovel      = 3,
    Net         = 4,
    WateringCan = 5,
    Sow         = 6,
};

inline constexpr int ToolCount = 7;
```

## Usage

Use `Tool` values with tool action contexts.

> Enum: [[MMAPI::Player::Tool|API-MMAPI-Player-Tool]]

```cpp
if (ctx.GetTool() == MMAPI::Player::Tool::PickAxe)
{
    MMAPI::Log::Info("Pickaxe action.");
}
```

> [!IMPORTANT]
> The enum is the public API. MMAPI converts each enum value to the corresponding game tool action.
