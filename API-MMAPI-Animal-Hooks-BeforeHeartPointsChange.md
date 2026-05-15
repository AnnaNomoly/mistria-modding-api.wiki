# API: MMAPI::Animal::Hooks::BeforeHeartPointsChange

> [[API Reference|API-Reference]] / [[MMAPI::Animal|API-MMAPI-Animal]]

Registers a callback that runs before the game applies a heart-point delta to an animal.

## Syntax

```cpp
MMAPI::Status BeforeHeartPointsChange(
    void(*callback)(MMAPI::Animal::HeartPointsChangedContext&)
);
```

## Context

The callback receives [[MMAPI::Animal::HeartPointsChangedContext|API-MMAPI-Animal-HeartPointsChangedContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetAmount()` | Returns the heart-point delta the game is about to apply. Positive values increase affection and negative values reduce it. |
| `ctx.SetAmount(amount)` | Replaces the delta before the game applies it. Use `0.0` to suppress the change. |

## Parameters

`callback`
: A function called with a mutable context. Use `ctx.SetAmount()` to modify the amount before the game processes it.

## Usage

```cpp
void HandleAnimalHeartPointsChange(MMAPI::Animal::HeartPointsChangedContext& ctx)
{
    // Double the heart points the game would otherwise apply.
    ctx.SetAmount(ctx.GetAmount() * 2.0);
}

MMAPI::Animal::Hooks::BeforeHeartPointsChange(HandleAnimalHeartPointsChange);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
