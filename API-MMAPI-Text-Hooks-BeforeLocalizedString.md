# API: MMAPI::Text::Hooks::BeforeLocalizedString

> [[API Reference|API-Reference]] / [[MMAPI::Text|API-MMAPI-Text]]

Registers a callback that runs before the game's Localizer resolves a key.

## Syntax

```cpp
MMAPI::Status BeforeLocalizedString(
    void(*callback)(MMAPI::Text::LocalizedStringContext&)
);
```

## Context

The callback receives [[MMAPI::Text::LocalizedStringContext|API-MMAPI-Text-LocalizedStringContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetKey()` | Returns the localization key the game is about to resolve. |
| `ctx.SetKey(key)` | Replaces the localization key before the game resolves it. |

## Parameters

`callback`
: A function called with a mutable [[MMAPI::Text::LocalizedStringContext|API-MMAPI-Text-LocalizedStringContext]]. Use `ctx.SetKey()` to redirect to a different localization key.

## Usage

```cpp
void HandleLocalizedString(MMAPI::Text::LocalizedStringContext& ctx)
{
    if (ctx.GetKey() == "items/old_item/name")
        ctx.SetKey("items/new_item/name");
}

MMAPI::Text::Hooks::BeforeLocalizedString(HandleLocalizedString);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
