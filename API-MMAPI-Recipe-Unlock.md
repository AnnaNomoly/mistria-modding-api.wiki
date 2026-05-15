# API: MMAPI::Recipe::Unlock

> [[API Reference|API-Reference]] / [[MMAPI::Recipe|API-MMAPI-Recipe]]

Unlocks a cooking recipe by item ID.

## Syntax

```cpp
bool Unlock(
    int  item_id,
    bool show_popup = true
);
```

## Parameters

#### item_id

The item ID for the recipe to unlock.

#### show_popup

When `true`, displays the game's recipe unlocked popup if the recipe was newly unlocked.

## Usage

```cpp
bool unlocked = MMAPI::Recipe::Unlock(1234);
```

To unlock silently:

```cpp
MMAPI::Recipe::Unlock(1234, false);
```

> [!IMPORTANT]
> When `show_popup` is `true`, requires [[MMAPI::Recipe::Enable|API-MMAPI-Recipe-Enable]] to have been called; otherwise the popup is skipped but the unlock still happens.

## Return Value

Returns `true` if the recipe was newly unlocked. Returns `false` if the recipe was already unlocked or if the recipe unlock data cannot be read.
