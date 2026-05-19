# API: MMAPI::Fish::HasLoot

> [[API Reference|API-Reference]] / [[MMAPI::Fish|API-MMAPI-Fish]]

Returns whether a live fish instance has populated loot data.

## Syntax

```cpp
bool HasLoot(YYTK::CInstance* fish);
```

## Return Value

Returns `true` if `fish.fish_loot` exists on the instance; otherwise `false`.

## Notes

Use this as a cheap gate inside [[MMAPI::Instance::Hooks::OnObjectCall|API-MMAPI-Instance-Hooks-OnObjectCall]] callbacks for `MMAPI::Instance::Objects::Fish`. The game may create the fish instance a few frames before loot is attached.
