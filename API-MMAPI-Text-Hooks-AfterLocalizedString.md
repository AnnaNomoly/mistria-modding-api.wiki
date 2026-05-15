# API: MMAPI::Text::Hooks::AfterLocalizedString

> [[API Reference|API-Reference]] / [[MMAPI::Text|API-MMAPI-Text]]

Registers a callback that runs after the game's Localizer resolves a key, allowing your mod to post-process the resolved string.

## Syntax

```cpp
MMAPI::Status AfterLocalizedString(
    void(*callback)(MMAPI::Text::AfterLocalizedStringContext&)
);
```

## Context

The callback receives [[MMAPI::Text::AfterLocalizedStringContext|API-MMAPI-Text-AfterLocalizedStringContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetKey()` | Returns the localization key the game resolved. |
| `ctx.GetResolved()` | Returns the localized string produced by the game. |
| `ctx.SetResolved(value)` | Replaces the localized string the game receives. |

## Parameters

`callback`
: A function called with a mutable [[MMAPI::Text::AfterLocalizedStringContext|API-MMAPI-Text-AfterLocalizedStringContext]] containing the localization key and the resolved string. Use `ctx.SetResolved()` to substitute the string the game receives, useful for placeholder substitution in localized templates.

## Usage

Substitute a `<BUG>` placeholder in a localized notification template:

```cpp
void HandleAfterLocalizedString(MMAPI::Text::AfterLocalizedStringContext& ctx)
{
    if (ctx.GetKey() == "Notifications/Mods/Bug Radar/bug_detected")
    {
        std::string resolved(ctx.GetResolved());
        size_t pos = resolved.find("<BUG>");
        if (pos != std::string::npos)
        {
            resolved.replace(pos, 5, current_bug_name);
            ctx.SetResolved(std::move(resolved));
        }
    }
}

MMAPI::Text::Hooks::AfterLocalizedString(HandleAfterLocalizedString);
```

> [!WARNING]
> Calling `MMAPI::Text::GetLocalizedString` from inside this callback will recursively trigger the same hook. Make sure your callback returns early on keys that aren't relevant.

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
