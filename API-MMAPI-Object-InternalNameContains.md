# API: MMAPI::Object::InternalNameContains

> [[API Reference|API-Reference]] / [[MMAPI::Object|API-MMAPI-Object]]

Returns whether an object ID resolves to an internal name containing a text fragment.

## Syntax

```cpp
bool InternalNameContains(int object_id, const std::string& name_part);
```

## Parameters

#### object_id

The object ID to check.

#### name_part

The internal object name fragment to search for.

## Usage

```cpp
if (MMAPI::Object::InternalNameContains(object_id, "tree"))
{
    MMAPI::Log::Info("Tree-like object.");
}
```

## Return Value

`true` if the resolved internal name contains `name_part`; otherwise `false`.
