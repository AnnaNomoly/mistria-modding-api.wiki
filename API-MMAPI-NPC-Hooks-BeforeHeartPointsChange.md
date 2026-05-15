# API: MMAPI::NPC::Hooks::BeforeHeartPointsChange

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Registers a callback that runs before the game applies a heart-point delta to an NPC.

## Syntax

```cpp
MMAPI::Status BeforeHeartPointsChange(
    void(*callback)(MMAPI::NPC::HeartPointsChangedContext&)
);
```

## Context

The callback receives [[MMAPI::NPC::HeartPointsChangedContext|API-MMAPI-NPC-HeartPointsChangedContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetAmount()` | Returns the heart-point delta the game is about to apply. Positive values increase affection and negative values reduce it. |
| `ctx.SetAmount(amount)` | Replaces the delta before the game applies it. Use `0.0` to suppress the change. |

## Parameters

`callback`
: A function called with a mutable context. Use `ctx.SetAmount()` to modify the amount before the game processes it.

## Usage

```cpp
void HandleNpcHeartPointsChange(MMAPI::NPC::HeartPointsChangedContext& ctx)
{
    // Double the heart points the game would otherwise apply.
    ctx.SetAmount(ctx.GetAmount() * 2.0);
}

MMAPI::NPC::Hooks::BeforeHeartPointsChange(HandleNpcHeartPointsChange);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
