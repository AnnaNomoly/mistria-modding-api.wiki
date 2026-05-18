# API: MMAPI::NPC::SetActivityOverride

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Pins an NPC to a specific routine activity.

## Syntax

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
void SetActivityOverride(MMAPI::NPC::Ids npc, const std::string& activity_name);
```

## Parameters

#### npc

The NPC to override.

#### activity_name

The internal activity name to substitute, such as `"reading"` or `"narrows_workout"`.

## Usage

```cpp
MMAPI::NPC::Enable();
MMAPI::NPC::SetActivityOverride(MMAPI::NPC::Ids::Reina, "reading");
```

## Notes

Requires [[MMAPI::NPC::Enable|API-MMAPI-NPC-Enable]] so the activity hook is installed.

Activity names are members of `globalInstance.__activity__`. Names are resolved when the hook fires; invalid names are ignored by the substitution path.

Activity and NPC compatibility matters. If an NPC does not have the animations or routine support for an activity, the game may visually fall back or repeatedly retry activity selection.

Known compatibility note: Reina can be pinned to `"reading"`; this path was confirmed in-game as a numeric activity request (`Self.request = int64(81)`). Treat other arbitrary activity assignments as compatibility-sensitive until tested.
