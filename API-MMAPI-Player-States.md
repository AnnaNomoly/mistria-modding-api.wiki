# API: MMAPI::Player::States

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Represents the known Fields of Mistria player states.

The enum values match the ordered `__player_state__` array in the game data.

## Syntax

```cpp
enum class States : int
{
    Default        = 0,
    Celebrate      = 1,
    Cutscene       = 2,
    Knockback      = 3,
    Jump           = 4,
    DownSmash      = 5,
    Hurt           = 6,
    Electrocute    = 7,
    AnimateAndThen = 8,
    Swim           = 9,
    ThrowItem      = 10,
    HoldToUse      = 11,
    Tool           = 12,
    Sword          = 13,
    Fishing        = 14,
    WhirlPool      = 15,
    Spell          = 16,
    Diving         = 17,
    Underwater     = 18,
    Resurface      = 19,
    Pathfind       = 20,
    Dummy          = 21,
    MountDefault   = 22,
    MountJump      = 23
};
```

## Usage

> Enum: [[MMAPI::Player::States|API-MMAPI-Player-States]]

```cpp
bool using_item = MMAPI::Player::IsInState(MMAPI::Player::States::HoldToUse);
```

> [!IMPORTANT]
> The enum is the public API. MMAPI converts each enum value to the corresponding internal player state ID when needed.
