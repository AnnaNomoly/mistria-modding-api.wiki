# API: MMAPI::Object::HasNodeHitpoints

> [[API Reference|API-Reference]] / [[MMAPI::Object|API-MMAPI-Object]]

Returns whether an object or node exposes hitpoints.

## Syntax

```cpp
bool HasNodeHitpoints(YYTK::RValue object_or_node);
bool HasNodeHitpoints(YYTK::CInstance* instance);
```

## Parameters

#### object_or_node

The object, node, or object renderer value to inspect.

#### instance

The live object renderer instance to inspect.

## Usage

```cpp
if (MMAPI::Object::HasNodeHitpoints(instance))
{
    YYTK::RValue hp = MMAPI::Object::GetNodeHitpoints(instance);
}
```

## Return Value

`true` if hitpoints are available; otherwise `false`.
