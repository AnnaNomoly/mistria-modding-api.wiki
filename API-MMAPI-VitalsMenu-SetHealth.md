# API: MMAPI::VitalsMenu::SetHealth

> [[API Reference|API-Reference]] / [[MMAPI::VitalsMenu|API-MMAPI-VitalsMenu]]

Updates the HUD health bar's displayed current-value fill. **Does not modify Ari's actual health.** Only the rendered bar changes.

MMAPI uses the live VitalsMenu observed by [[MMAPI::VitalsMenu::Enable|API-MMAPI-VitalsMenu-Enable]], so callers do not need to pass Self/Other.

## Syntax

```cpp
bool SetHealth(int current_health, int max_health);
```

## Parameters

`current_health`
: The current health value to display.

`max_health`
: The max health value to display (used to size the bar fill ratio).

## Usage

```cpp
// Re-render the HUD bar after a non-game-driven HP change.
MMAPI::VitalsMenu::SetHealth(current_health, max_health);
```

> [!IMPORTANT]
> Requires [[MMAPI::VitalsMenu::Enable|API-MMAPI-VitalsMenu-Enable]] to have been called, and at least one [[set_max_health|API-MMAPI-VitalsMenu-SetMaxHealth]] call to have been observed (which is what latches the VitalsMenu context).

## Return Value

`true` if the update script was invoked; `false` if no VitalsMenu context has been latched yet.
