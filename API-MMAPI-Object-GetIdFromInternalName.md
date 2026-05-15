# API: MMAPI::Object::GetIdFromInternalName

> [[API Reference|API-Reference]] / [[MMAPI::Object|API-MMAPI-Object]]

Gets an object ID from an internal object name.

## Syntax

```cpp
YYTK::RValue GetIdFromInternalName(const std::string& internal_name);
```

## Parameters

#### internal_name

The internal object name to resolve.

## Usage

```cpp
YYTK::RValue id = MMAPI::Object::GetIdFromInternalName("obj_chest");
if (MMAPI::Engine::IsNumeric(id))
{
    int object_id = static_cast<int>(id.ToInt64());
}
```

## Return Value

The object ID as a `YYTK::RValue`, or an undefined `YYTK::RValue` if the object cannot be found.

## Notes

The lookup supports custom objects by using the same script-backed cache as [[MMAPI::Object::GetInternalName|API-MMAPI-Object-GetInternalName]].
