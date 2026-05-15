# API: MMAPI::Object::IsInternalName

> [[API Reference|API-Reference]] / [[MMAPI::Object|API-MMAPI-Object]]

Returns whether an object ID resolves to an exact internal name.

## Syntax

```cpp
bool IsInternalName(int object_id, const std::string& internal_name);
```

## Parameters

#### object_id

The object ID to check.

#### internal_name

The exact internal object name to compare.

## Usage

```cpp
if (MMAPI::Object::IsInternalName(object_id, "obj_chest"))
{
    MMAPI::Log::Info("Found a chest.");
}
```

## Return Value

`true` if the object ID resolves to `internal_name`; otherwise `false`.
