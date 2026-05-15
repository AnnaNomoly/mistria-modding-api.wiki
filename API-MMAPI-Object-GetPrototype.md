# API: MMAPI::Object::GetPrototype

> [[API Reference|API-Reference]] / [[MMAPI::Object|API-MMAPI-Object]]

Gets a node's prototype struct.

## Syntax

```cpp
YYTK::RValue GetPrototype(YYTK::RValue node);
```

## Parameters

#### node

The node struct to inspect.

## Usage

```cpp
YYTK::RValue prototype = MMAPI::Object::GetPrototype(node);
```

## Return Value

The prototype struct as a `YYTK::RValue`, or an undefined `YYTK::RValue` if the node does not have a prototype.
