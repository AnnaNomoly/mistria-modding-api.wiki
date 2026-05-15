# API: MMAPI::Object::GetCategoryId

> [[API Reference|API-Reference]] / [[MMAPI::Object|API-MMAPI-Object]]

Gets an object category ID from an object prototype, node struct, or live object renderer instance.

## Syntax

```cpp
YYTK::RValue GetCategoryId(YYTK::RValue object_or_node);
YYTK::RValue GetCategoryId(YYTK::CInstance* instance);
```

## Parameters

#### object_or_node

The object, node, or object renderer value to inspect.

#### instance

The live object renderer instance to inspect.

## Usage

```cpp
YYTK::RValue category = MMAPI::Object::GetCategoryId(node);
```

## Return Value

The category ID as a `YYTK::RValue`, or an undefined `YYTK::RValue` if no category ID can be found.
