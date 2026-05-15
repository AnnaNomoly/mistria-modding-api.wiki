# API: MMAPI::Engine::IsObject

> [[API Reference|API-Reference]] / [[MMAPI::Engine|API-MMAPI-Engine]]

Returns whether a `YYTK::RValue` holds a GML object or struct.

## Syntax

    bool IsObject(
        YYTK::RValue value
    );

## Parameters

#### value

The `YYTK::RValue` to test.

## Return Value

Returns `true` if `value` is `VALUE_OBJECT`; otherwise returns `false`.
