# API: MMAPI::NPC::BeforeActivityChangeContext

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Context passed to [[MMAPI::NPC::Hooks::BeforeActivityChange|API-MMAPI-NPC-Hooks-BeforeActivityChange]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `MMAPI::NPC::Ids GetNpc() const` | Returns the NPC whose routine is about to request an activity. |
| `std::string_view GetActivityName() const` | Returns the requested activity name when the game supplied one. May be empty for numeric activity requests. |
| `void Allow()` | Lets the requested activity proceed. |
| `void Deny()` | Prevents the activity request from reaching the game script. |
| `void Substitute(const std::string& activity_name)` | Replaces the requested activity with another activity name. |
| `Decision GetDecision() const` | Returns the current decision: `Allow`, `Deny`, or `Substitute`. |
| `std::string_view GetSubstituteName() const` | Returns the substitute activity name when the decision is `Substitute`. |

## Usage

```cpp
void HandleActivity(MMAPI::NPC::BeforeActivityChangeContext& ctx)
{
    if (ctx.GetNpc() == MMAPI::NPC::Ids::Reina)
        ctx.Substitute("reading");
}
```

## Notes

Substitution names must match members of `globalInstance.__activity__`. If a substitute name cannot be resolved, MMAPI skips the substitution and lets the original request continue.

Activity overrides registered with [[SetActivityOverride|API-MMAPI-NPC-SetActivityOverride]] are applied before this callback runs, so the callback can inspect or change the override decision.

Activity and NPC compatibility still matters. For example, pinning Reina to `"reading"` was confirmed to resolve through the game's activity id path (`Self.request = int64(81)`), but arbitrary NPC/activity pairs may not have compatible animations or routine support.
