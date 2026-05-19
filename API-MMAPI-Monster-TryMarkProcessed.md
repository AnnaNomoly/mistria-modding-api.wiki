# API: MMAPI::Monster::TryMarkProcessed

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Marks a live monster instance as processed for the current mod.

## Syntax

```cpp
bool TryMarkProcessed(YYTK::CInstance* monster);
```

## Usage

```cpp
void OnBatTick(YYTK::CInstance* monster)
{
    if (!MMAPI::Monster::TryMarkProcessed(monster))
        return;

    MMAPI::Monster::SetDamage(monster, 1.0);
}

MMAPI::Instance::Hooks::OnObjectCall(MMAPI::Instance::Objects::MonsterBat, OnBatTick);
```

## Return Value

Returns `true` only the first time this mod calls it for a given monster after finite hit points are present. Returns `false` if the monster is null, hit points are not ready, or the monster has already been marked by this mod.

## Notes

MMAPI stores a per-mod tag on the instance, using the mod name from [[MMAPI::Initialize|API-MMAPI-Initialize]], so different mods do not collide.
