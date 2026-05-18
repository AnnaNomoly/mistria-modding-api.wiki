# API: MMAPI::NPC::GetCurrentActivity

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Returns the NPC's current activity name when MMAPI can resolve it.

## Syntax

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
std::string GetCurrentActivity(MMAPI::NPC::Ids npc);
```

## Parameters

#### npc

The NPC to read.

## Usage

```cpp
std::string activity = MMAPI::NPC::GetCurrentActivity(MMAPI::NPC::Ids::Reina);
if (!activity.empty())
{
    MMAPI::Log::Info("Reina activity: %s", activity.c_str());
}
```

## Return Value

Returns the internal activity name, or an empty string if the NPC data, activity handler, or activity value cannot be resolved.

## Notes

This reads the NPC database's `activity_handler.activity` value. It is best-effort and does not require a live `obj_npc` instance in the current room.
