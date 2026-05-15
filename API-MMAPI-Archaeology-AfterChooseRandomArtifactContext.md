# API: MMAPI::Archaeology::AfterChooseRandomArtifactContext

> [[API Reference|API-Reference]] / [[MMAPI::Archaeology|API-MMAPI-Archaeology]]

Context passed to [[MMAPI::Archaeology::Hooks::AfterChooseRandomArtifact|API-MMAPI-Archaeology-Hooks-AfterChooseRandomArtifact]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `int GetItemId() const` | Returns the item_id of the artifact the game's choose_random_artifact script rolled. |
| `void SetItemId(int item_id)` | Overrides the item the dig spot will yield. Use this to swap the rolled artifact with a custom item (e.g. a seasonal collectible). Set the new item_id with `MMAPI::Item::GetIdFromInternalName(...)` and pass it here. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
