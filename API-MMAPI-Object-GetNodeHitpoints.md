# API: MMAPI::Object::GetNodeHitpoints

> [[API Reference|API-Reference]] / [[MMAPI::Object|API-MMAPI-Object]]

Gets node hitpoints from an object or node.

## Syntax

```cpp
YYTK::RValue GetNodeHitpoints(YYTK::RValue object_or_node);
YYTK::RValue GetNodeHitpoints(YYTK::CInstance* instance);
```

## Parameters

#### object_or_node

The object, node, or object renderer value to inspect.

#### instance

The live object renderer instance to inspect.

## Usage

```cpp
YYTK::RValue hp = MMAPI::Object::GetNodeHitpoints(instance);
```

## Return Value

The node hitpoints as a `YYTK::RValue`, or an undefined `YYTK::RValue` if hitpoints are unavailable.
