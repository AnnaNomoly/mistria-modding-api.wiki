# API: MMAPI::NPC::LearnGiftPreference

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Marks the given gift preference as learned on the live NPC instance.

## Syntax

```cpp
void LearnGiftPreference(
    YYTK::CInstance* npc,
    int item_id
);
```

## Parameters

#### npc

The live NPC instance.

#### item_id

The item ID to mark as learned.

## Usage

```cpp
MMAPI::NPC::LearnGiftPreference(Self, item_id);
```

## Return Value

This function does not return a value.

> [!NOTE]
> If the required NPC instance data is unavailable, this function does nothing.
