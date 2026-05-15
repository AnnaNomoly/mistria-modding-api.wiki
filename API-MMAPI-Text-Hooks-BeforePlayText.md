# API: MMAPI::Text::Hooks::BeforePlayText

> [[API Reference|API-Reference]] / [[MMAPI::Text|API-MMAPI-Text]]

Registers a callback that runs before the game plays a textbox.

## Syntax

```cpp
MMAPI::Status BeforePlayText(
    void(*callback)(MMAPI::Text::PlayTextContext&)
);
```

## Context

The callback receives [[MMAPI::Text::PlayTextContext|API-MMAPI-Text-PlayTextContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetKey()` | Returns the textbox localization key the game is about to play. |
| `ctx.SetKey(key)` | Replaces the textbox key before the game processes it. |
| `ctx.Cancel()` | Prevents this textbox line from playing. |

## Parameters

`callback`
: A function called with a mutable [[MMAPI::Text::PlayTextContext|API-MMAPI-Text-PlayTextContext]]. Use `ctx.SetKey()` to redirect to a different textbox key, or `ctx.Cancel()` to suppress it.

## Usage

```cpp
void HandlePlayText(MMAPI::Text::PlayTextContext& ctx)
{
    // Suppress a specific textbox.
    if (ctx.GetKey() == "tutorial/redundant_message")
        ctx.Cancel();
}

MMAPI::Text::Hooks::BeforePlayText(HandlePlayText);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
