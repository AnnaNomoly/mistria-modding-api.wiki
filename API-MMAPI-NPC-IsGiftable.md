# API: MMAPI::NPC::IsGiftable

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Returns whether an NPC can currently receive a gift today.

## Syntax

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
bool IsGiftable(MMAPI::NPC::Ids npc);
```

## Parameters

#### npc

The NPC to check.

## Usage

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
if (MMAPI::NPC::IsGiftable(MMAPI::NPC::Ids::Adeline))
{
    MMAPI::Log::Info("Adeline can receive a gift.");
}
```

## Return Value

`true` if the NPC's `gift_flag` is set; otherwise `false`.
