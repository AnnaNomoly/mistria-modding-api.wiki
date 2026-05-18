# API: MMAPI::T2::ReadAllWorldFacts

> [[API Reference|API-Reference]] / [[MMAPI::T2|API-MMAPI-T2]]

Returns the full world-fact registry as a GameMaker struct.

## Syntax

```cpp
YYTK::RValue ReadAllWorldFacts();
```

## Usage

```cpp
YYTK::RValue facts = MMAPI::T2::ReadAllWorldFacts();
if (facts.m_Kind == YYTK::VALUE_OBJECT)
{
    for (const auto& [name, value] : facts.ToMap())
        MMAPI::Log::Info("World fact: %s", name.c_str());
}
```

## Return Value

Returns a `VALUE_OBJECT` whose members are world fact names mapped to their current values, or undefined if the T2 context is not available.

## Notes

Requires [[MMAPI::T2::Enable|API-MMAPI-T2-Enable]]. The T2 calling context is latched from the game's T2 read flow, so this can return undefined before that context has been observed.

World facts are the game's narrative state store, used by dialogue, mail, quests, and related progression gates.
