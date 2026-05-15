# API: MMAPI::Object::GetNode

> [[API Reference|API-Reference]] / [[MMAPI::Object|API-MMAPI-Object]]

Gets the node struct from a live object renderer instance.

## Syntax

```cpp
YYTK::RValue GetNode(YYTK::CInstance* instance);
```

## Parameters

#### instance

The object renderer instance to inspect.

## Usage

```cpp
YYTK::RValue node = MMAPI::Object::GetNode(instance);
if (node.m_Kind != YYTK::VALUE_UNDEFINED)
{
    YYTK::RValue prototype = MMAPI::Object::GetPrototype(node);
}
```

## Return Value

The node struct as a `YYTK::RValue`, or an undefined `YYTK::RValue` if the instance does not have a node.
