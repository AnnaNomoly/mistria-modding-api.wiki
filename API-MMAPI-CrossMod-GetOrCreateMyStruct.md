# API: MMAPI::CrossMod::GetOrCreateMyStruct

> [[API Reference|API-Reference]] / [[MMAPI::CrossMod|API-MMAPI-CrossMod]]

Gets this mod's shared cross-mod struct.

## Syntax

```cpp
YYTK::RValue GetOrCreateMyStruct();
```

## Usage

```cpp
YYTK::RValue data = MMAPI::CrossMod::GetOrCreateMyStruct();
if (data.m_Kind == YYTK::VALUE_OBJECT)
{
    MMAPI::Engine::StructVariableSet(data, "version", "1.0.0");
}
```

## Return Value

Returns this mod's struct under the shared `__YYTK` root. Returns an empty `YYTK::RValue` if MMAPI is not initialized or the global instance is unavailable.

## Notes

The struct is keyed by the mod name passed to [[MMAPI::Initialize|API-MMAPI-Initialize]] and is created on first use.
