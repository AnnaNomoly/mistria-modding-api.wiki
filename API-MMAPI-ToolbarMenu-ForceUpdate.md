# API: MMAPI::ToolbarMenu::ForceUpdate

> [[API Reference|API-Reference]] / [[MMAPI::ToolbarMenu|API-MMAPI-ToolbarMenu]]

Forces the toolbar menu to re-run its update script. Useful after a mod programmatically changes equipped slots, stack counts, or anything else the toolbar reflects. Without it, the visible toolbar may not refresh until the next natural update tick.

MMAPI uses the live ToolbarMenu observed by [[MMAPI::ToolbarMenu::Enable|API-MMAPI-ToolbarMenu-Enable]], so callers do not need to pass Self/Other.

## Syntax

```cpp
bool ForceUpdate();
```

## Usage

```cpp
// After modifying Ari's equipped slots, force the toolbar to redraw.
MMAPI::ToolbarMenu::ForceUpdate();
```

> [!IMPORTANT]
> Requires [[MMAPI::ToolbarMenu::Enable|API-MMAPI-ToolbarMenu-Enable]] to have been called, and at least one toolbar update tick to have been observed (i.e. the player is past the title screen).

## Return Value

`true` if the update script was invoked; `false` if no ToolbarMenu context has been latched yet (mod was just initialized, still at title menu, etc.).
