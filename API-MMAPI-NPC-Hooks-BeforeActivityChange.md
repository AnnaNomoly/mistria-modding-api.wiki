# API: MMAPI::NPC::Hooks::BeforeActivityChange

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Registers a callback that runs before the routine system requests a new activity for an NPC.

## Syntax

```cpp
MMAPI::Status BeforeActivityChange(
    void(*callback)(MMAPI::NPC::BeforeActivityChangeContext&)
);
```

## Context

The callback receives [[MMAPI::NPC::BeforeActivityChangeContext|API-MMAPI-NPC-BeforeActivityChangeContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetNpc()` | Returns the NPC whose activity is being requested. |
| `ctx.GetActivityName()` | Returns the requested activity name, when available. |
| `ctx.Allow()` | Lets the activity request proceed. |
| `ctx.Deny()` | Prevents the activity request from running. |
| `ctx.Substitute(name)` | Requests a different activity by internal name. |

## Parameters

`callback`
: A function called with a mutable activity-change context.

## Usage

```cpp
void BeforeNpcActivity(MMAPI::NPC::BeforeActivityChangeContext& ctx)
{
    if (ctx.GetNpc() == MMAPI::NPC::Ids::Reina)
        ctx.Substitute("reading");
}

MMAPI::NPC::Hooks::BeforeActivityChange(BeforeNpcActivity);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.

## Notes

Use [[SetActivityOverride|API-MMAPI-NPC-SetActivityOverride]] for the common "always pin this NPC to this activity" case. Use this hook for conditional logic, logging, denial, substitution, or coordination across multiple NPCs.

The hook operates per NPC. Override-map decisions are applied before your callback, and your callback can allow, deny, or substitute the final request.
