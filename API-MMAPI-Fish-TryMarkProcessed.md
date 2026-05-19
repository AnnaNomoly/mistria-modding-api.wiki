# API: MMAPI::Fish::TryMarkProcessed

> [[API Reference|API-Reference]] / [[MMAPI::Fish|API-MMAPI-Fish]]

Marks a live fish instance as processed for the current mod.

## Syntax

```cpp
bool TryMarkProcessed(YYTK::CInstance* fish);
```

## Usage

```cpp
void OnFishTick(YYTK::CInstance* fish)
{
    if (!MMAPI::Fish::TryMarkProcessed(fish))
        return;

    auto item_id = MMAPI::Fish::TryGetItemId(fish);
}

MMAPI::Instance::Hooks::OnObjectCall(MMAPI::Instance::Objects::Fish, OnFishTick);
```

## Return Value

Returns `true` only the first time this mod calls it for a given fish after loot is present. Returns `false` if the fish is null, loot is not ready, or the fish has already been marked by this mod.

## Notes

MMAPI stores a per-mod tag on the instance, using the mod name from [[MMAPI::Initialize|API-MMAPI-Initialize]], so different mods do not collide.
