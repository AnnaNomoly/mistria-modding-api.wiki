# API: MMAPI::NPC::GetData

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Gets the NPC database entry for an NPC.

## Syntax

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
YYTK::RValue GetData(MMAPI::NPC::Ids npc);
```

## Parameters

#### npc

The NPC to read.

## Usage

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
YYTK::RValue npc = MMAPI::NPC::GetData(MMAPI::NPC::Ids::Celine);
if (npc.m_Kind != YYTK::VALUE_UNDEFINED)
{
    YYTK::RValue heart_points = npc.GetMember("heart_points");
}
```

## Return Value

Returns the NPC data struct as a `YYTK::RValue`. Returns an undefined `YYTK::RValue` if the NPC data is unavailable.
