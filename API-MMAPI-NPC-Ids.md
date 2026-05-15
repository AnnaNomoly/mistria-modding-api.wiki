# API: MMAPI::NPC::Ids

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Represents the known Fields of Mistria NPCs.

The enum values match the ordered `__npc_id__` array in the game data.

## Syntax

```cpp
enum class Ids : int
{
    Adeline   = 0,
    Balor     = 1,
    Caldarus  = 2,
    Celine    = 3,
    Darcy     = 4,
    Dell      = 5,
    Dozy      = 6,
    Eiland    = 7,
    Elsie     = 8,
    Errol     = 9,
    Hayden    = 10,
    Hemlock   = 11,
    Henrietta = 12,
    Holt      = 13,
    Josephine = 14,
    Juniper   = 15,
    Landen    = 16,
    Louis     = 17,
    Luc       = 18,
    Maple     = 19,
    March     = 20,
    Merri     = 21,
    Nora      = 22,
    Olric     = 23,
    Reina     = 24,
    Ryis      = 25,
    Seridia   = 26,
    Stillwell = 27,
    Taliferro = 28,
    Terithia  = 29,
    Valen     = 30,
    Vera      = 31,
    Wheedle   = 32,
    Zorel     = 33
};
```

## Usage

Pass an `Ids` value to NPC APIs instead of using internal NPC IDs or internal names directly.

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
int hearts = MMAPI::NPC::GetHeartPoints(MMAPI::NPC::Ids::Celine);
```

> [!IMPORTANT]
> The enum is the public API. MMAPI converts each enum value to the corresponding internal NPC ID when reading or writing NPC data.
