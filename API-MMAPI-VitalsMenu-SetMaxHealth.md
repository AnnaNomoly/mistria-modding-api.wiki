# API: MMAPI::VitalsMenu::SetMaxHealth

> [[API Reference|API-Reference]] / [[MMAPI::VitalsMenu|API-MMAPI-VitalsMenu]]

Updates the HUD health bar's displayed maximum value. **Does not modify Ari's actual max health.** Only the rendered bar's max changes. Typically paired with [[SetHealth|API-MMAPI-VitalsMenu-SetHealth]] so the current-fill stays consistent with the new max.

MMAPI uses the live VitalsMenu observed by [[MMAPI::VitalsMenu::Enable|API-MMAPI-VitalsMenu-Enable]], so callers do not need to pass Self/Other.

## Syntax

```cpp
bool SetMaxHealth(int max_health);
```

## Parameters

`max_health`
: The new max health value to display.

## Usage

```cpp
// After buffing Ari's max HP, sync the HUD bar.
MMAPI::VitalsMenu::SetMaxHealth(200);
MMAPI::VitalsMenu::SetHealth(current_health, 200);
```

> [!IMPORTANT]
> Requires [[MMAPI::VitalsMenu::Enable|API-MMAPI-VitalsMenu-Enable]] to have been called, and at least one `set_max_health` call to have been observed (i.e. the player is past the title screen and the HUD has initialized at least once).

## Return Value

`true` if the update script was invoked; `false` if no VitalsMenu context has been latched yet.
