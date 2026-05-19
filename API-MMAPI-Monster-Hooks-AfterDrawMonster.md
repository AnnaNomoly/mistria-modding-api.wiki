# API: MMAPI::Monster::Hooks::AfterDrawMonster

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Registers a callback that runs after the game's `draw@gml_Object_par_monster_Create_0` script, fires once per monster per frame when the monster is visible and rendering.

The callback receives the live monster instance, which exposes `monster_id`, `hit_points`, and the built-in position variables via `MMAPI::Engine::InstanceVariableGet(instance, "x"|"y")`. Use for in-world overlays drawn relative to the monster (health bars, status indicators, debug markers).

## Syntax

```cpp
MMAPI::Status AfterDrawMonster(
    void(*callback)(YYTK::CInstance* monster)
);
```

## Usage

```cpp
MMAPI::Monster::Hooks::AfterDrawMonster(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Monster::Enable()`.

## Notes

This hook does not use a context struct. The callback receives only the live monster instance:

```cpp
void OnAfterDrawMonster(YYTK::CInstance* monster);
```
