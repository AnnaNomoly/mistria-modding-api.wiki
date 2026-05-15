# API: MMAPI::NPC::GetLikedGifts

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Gets the item IDs this NPC likes as gifts.

## Syntax

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
YYTK::RValue GetLikedGifts(MMAPI::NPC::Ids npc);
```

## Parameters

#### npc

The NPC to read.

## Usage

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
YYTK::RValue liked_gifts = MMAPI::NPC::GetLikedGifts(MMAPI::NPC::Ids::Reina);
```

## Return Value

Returns the liked gift item ID buffer as a `YYTK::RValue`. Returns an undefined `YYTK::RValue` if the NPC is not found.
