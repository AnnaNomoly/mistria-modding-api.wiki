# API: MMAPI::NPC::GetLovedGifts

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Gets the item IDs this NPC loves as gifts.

## Syntax

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
YYTK::RValue GetLovedGifts(MMAPI::NPC::Ids npc);
```

## Parameters

#### npc

The NPC to read.

## Usage

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
YYTK::RValue loved_gifts = MMAPI::NPC::GetLovedGifts(MMAPI::NPC::Ids::Reina);
```

## Return Value

Returns the loved gift item ID buffer as a `YYTK::RValue`. Returns an undefined `YYTK::RValue` if the NPC is not found.
