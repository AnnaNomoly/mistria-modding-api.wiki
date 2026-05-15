# API: MMAPI::CrossMod::TryGetModStruct

> [[API Reference|API-Reference]] / [[MMAPI::CrossMod|API-MMAPI-CrossMod]]

Gets another mod's shared cross-mod struct if it exists.

## Syntax

```cpp
YYTK::RValue TryGetModStruct(const std::string& mod_name);
```

## Parameters

#### mod_name

The name of the mod to read from.

## Usage

```cpp
YYTK::RValue deep_dungeon = MMAPI::CrossMod::TryGetModStruct("DeepDungeon");
if (deep_dungeon.m_Kind == YYTK::VALUE_OBJECT &&
    MMAPI::Engine::StructVariableExists(deep_dungeon, "floor"))
{
    int floor = static_cast<int>(
        MMAPI::Engine::StructVariableGet(deep_dungeon, "floor").ToInt64()
    );
}
```

## Return Value

Returns the other mod's struct as a `YYTK::RValue`. Returns an empty `YYTK::RValue` if the shared root does not exist or the mod has not published a struct.

## Notes

Always check that the returned value is an object before reading members from it.
