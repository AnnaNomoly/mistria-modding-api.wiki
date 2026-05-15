# API: MMAPI::Object::GetInternalName

> [[API Reference|API-Reference]] / [[MMAPI::Object|API-MMAPI-Object]]

Gets an object's internal name from an object ID.

## Syntax

```cpp
YYTK::RValue GetInternalName(int object_id);
```

## Parameters

#### object_id

The object ID to resolve.

## Usage

```cpp
YYTK::RValue object_name = MMAPI::Object::GetInternalName(object_id);
if (object_name.m_Kind != YYTK::VALUE_UNDEFINED)
{
    std::string internal_name = object_name.ToString();
}
```

> [!NOTE]
> The first call lazily builds an internal object ID -> name cache. Custom mod objects are absent from `globalInstance.__object_id__`, so MMAPI resolves through `gml_Script_try_object_id_to_string` to support them.

## Return Value

The object internal name as a `YYTK::RValue`, or an undefined `YYTK::RValue` if the ID cannot be resolved.
