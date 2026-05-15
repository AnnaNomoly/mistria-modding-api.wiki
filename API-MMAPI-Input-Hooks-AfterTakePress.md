# API: MMAPI::Input::Hooks::AfterTakePress

> [[API Reference|API-Reference]] / [[MMAPI::Input|API-MMAPI-Input]]

Registers a callback that runs after the game's `take_press` script. The game has already computed whether the given input was pressed this frame; the callback can read that result and override it (for example, to swallow a press during a mod-controlled state).

## Syntax

```cpp
MMAPI::Status AfterTakePress(
    void(*callback)(MMAPI::Input::TakePressContext&)
);
```

## Context

The callback receives [[MMAPI::Input::TakePressContext|API-MMAPI-Input-TakePressContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetAction()` | Returns the input action the game checked. |
| `ctx.GetResult()` | Returns whether the game considered the action pressed this frame. |
| `ctx.SetResult(value)` | Replaces whether the game considers the action pressed. |

## Parameters

`callback`
: A function called with a mutable [[MMAPI::Input::TakePressContext|API-MMAPI-Input-TakePressContext]]. Use `ctx.GetAction()` to identify which input was checked, `ctx.GetResult()` to read the game-computed pressed state, and `ctx.SetResult(false)` to suppress the press.

## Usage

> Enum: [[MMAPI::Input::Actions|API-MMAPI-Input-Actions]]

```cpp
void HandleTakePress(MMAPI::Input::TakePressContext& ctx)
{
    if (ctx.GetAction() == MMAPI::Input::Actions::Interact && ctx.GetResult() && mod_is_blocking_interact)
        ctx.SetResult(false);
}

MMAPI::Input::Hooks::AfterTakePress(HandleTakePress);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
