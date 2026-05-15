# API: MMAPI::NPC::KnowsGiftPreference

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Returns true if the live NPC instance knows the given gift preference.

## Syntax

```cpp
bool KnowsGiftPreference(
    YYTK::CInstance* npc,
    int item_id
);
```

## Parameters

#### npc

The live NPC instance.

#### item_id

The item ID to check.

## Usage

```cpp
if (!MMAPI::NPC::KnowsGiftPreference(Self, item_id))
{
    MMAPI::NPC::LearnGiftPreference(Self, item_id);
}
```

## Return Value

Returns `true` if the NPC knows the gift preference. Returns `false` if the required NPC instance data is unavailable or the preference has not been learned.
