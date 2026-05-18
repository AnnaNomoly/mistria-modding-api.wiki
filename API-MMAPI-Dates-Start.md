# API: MMAPI::Dates::Start

> [[API Reference|API-Reference]] / [[MMAPI::Dates|API-MMAPI-Dates]]

Directly starts a date.

## Syntax

```cpp
MMAPI::Status Start(MMAPI::Dates::Ids date, MMAPI::NPC::Ids npc);
```

## Usage

```cpp
MMAPI::Dates::Enable();
MMAPI::Dates::Start(MMAPI::Dates::Ids::Beach, MMAPI::NPC::Ids::Reina);
```

## Return Value

Returns `MMAPI::Status::Success` if the date script was invoked, or `MMAPI::Status::InvalidParameter` if the script could not be resolved.

## Notes

Requires [[MMAPI::Dates::Enable|API-MMAPI-Dates-Enable]].

`Start()` bypasses eligibility gates such as day, heart level, schedule, and date availability. Use it for scripted content or testing where you intentionally control those preconditions.
