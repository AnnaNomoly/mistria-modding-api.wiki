# API: MMAPI::Object::GetObjectId

> [[API Reference|API-Reference]] / [[MMAPI::Object|API-MMAPI-Object]]

Gets an object ID from an object struct, node struct, or live object renderer instance.

## Syntax

```cpp
YYTK::RValue GetObjectId(YYTK::RValue object_or_node);
YYTK::RValue GetObjectId(YYTK::CInstance* instance);
```

## Parameters

#### object_or_node

The object, node, or object renderer value to inspect.

#### instance

The live object renderer instance to inspect.

## Usage

```cpp
YYTK::RValue id = MMAPI::Object::GetObjectId(instance);
if (MMAPI::Engine::IsNumeric(id))
{
    MMAPI::Log::Info("Object ID: %d", static_cast<int>(id.ToInt64()));
}
```

## Return Value

The object ID as a `YYTK::RValue`, or an undefined `YYTK::RValue` if no object ID can be found.
