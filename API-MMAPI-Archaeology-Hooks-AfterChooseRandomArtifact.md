# API: MMAPI::Archaeology::Hooks::AfterChooseRandomArtifact

> [[API Reference|API-Reference]] / [[MMAPI::Archaeology|API-MMAPI-Archaeology]]

Registers a callback that runs after the game rolls a random artifact for a dig spot.

## Syntax

```cpp
MMAPI::Status AfterChooseRandomArtifact(
    void(*callback)(MMAPI::Archaeology::AfterChooseRandomArtifactContext&)
);
```

## Context

The callback receives [[MMAPI::Archaeology::AfterChooseRandomArtifactContext|API-MMAPI-Archaeology-AfterChooseRandomArtifactContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetItemId()` | Returns the rolled artifact item id. |
| `ctx.SetItemId(item_id)` | Replaces the item id the game receives. |

## Usage

```cpp
void HandleArtifact(MMAPI::Archaeology::AfterChooseRandomArtifactContext& ctx)
{
    if (ctx.GetItemId() == old_item_id)
        ctx.SetItemId(new_item_id);
}

MMAPI::Archaeology::Hooks::AfterChooseRandomArtifact(HandleArtifact);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Archaeology::Enable()`.
