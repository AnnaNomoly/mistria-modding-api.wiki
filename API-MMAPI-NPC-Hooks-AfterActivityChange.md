# API: MMAPI::NPC::Hooks::AfterActivityChange

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Registers a callback that runs after MMAPI lets an NPC activity request run.

## Syntax

```cpp
MMAPI::Status AfterActivityChange(
    void(*callback)(MMAPI::NPC::AfterActivityChangeContext&)
);
```

## Context

The callback receives [[MMAPI::NPC::AfterActivityChangeContext|API-MMAPI-NPC-AfterActivityChangeContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetNpc()` | Returns the NPC whose activity request completed. |
| `ctx.GetActivityName()` | Returns the activity name MMAPI believes was assigned. |

## Parameters

`callback`
: A function called with an activity-change context.

## Usage

```cpp
void AfterNpcActivity(MMAPI::NPC::AfterActivityChangeContext& ctx)
{
    MMAPI::Log::Debug(
        "NPC %d activity: %s",
        static_cast<int>(ctx.GetNpc()),
        std::string(ctx.GetActivityName()).c_str()
    );
}

MMAPI::NPC::Hooks::AfterActivityChange(AfterNpcActivity);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.

## Notes

This hook does not fire when [[BeforeActivityChange|API-MMAPI-NPC-Hooks-BeforeActivityChange]] denies the request.
