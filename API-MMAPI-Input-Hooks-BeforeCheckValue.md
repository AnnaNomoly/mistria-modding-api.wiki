# API: MMAPI::Input::Hooks::BeforeCheckValue

> [[API Reference|API-Reference]] / [[MMAPI::Input|API-MMAPI-Input]]

Registers a callback that runs before the game's `check_value` script. The callback can remap the input ID before the game evaluates it, useful for implementing confusion effects, dynamic input rebinds, or accessibility remappings.

## Syntax

```cpp
MMAPI::Status BeforeCheckValue(
    void(*callback)(MMAPI::Input::CheckValueContext&)
);
```

## Context

The callback receives [[MMAPI::Input::CheckValueContext|API-MMAPI-Input-CheckValueContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetAction()` | Returns the input action the game is about to evaluate. |
| `ctx.SetAction(action)` | Replaces the action before the game evaluates it. |

## Parameters

`callback`
: A function called with a mutable [[MMAPI::Input::CheckValueContext|API-MMAPI-Input-CheckValueContext]]. Use `ctx.GetAction()` to read the action the game is about to check, and `ctx.SetAction(action)` to substitute a different one.

## Usage

> Enum: [[MMAPI::Input::Actions|API-MMAPI-Input-Actions]]

```cpp
void HandleCheckValue(MMAPI::Input::CheckValueContext& ctx)
{
    if (!confusion_is_active)
        return;

    MMAPI::Input::Actions action = ctx.GetAction();

    // Swap directional inputs.
    if      (action == MMAPI::Input::Actions::MoveUp)    ctx.SetAction(MMAPI::Input::Actions::MoveDown);
    else if (action == MMAPI::Input::Actions::MoveDown)  ctx.SetAction(MMAPI::Input::Actions::MoveUp);
    else if (action == MMAPI::Input::Actions::MoveLeft)  ctx.SetAction(MMAPI::Input::Actions::MoveRight);
    else if (action == MMAPI::Input::Actions::MoveRight) ctx.SetAction(MMAPI::Input::Actions::MoveLeft);
}

MMAPI::Input::Hooks::BeforeCheckValue(HandleCheckValue);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
