# API: MMAPI::Engine::IsNumeric

Returns whether a `YYTK::RValue` holds a numeric type.

## Syntax

    bool IsNumeric(
        YYTK::RValue value
    );

## Parameters

#### value

The `YYTK::RValue` to test.

## Return Value

Returns `true` if `value` is `VALUE_INT32`, `VALUE_INT64`, or `VALUE_REAL`; otherwise returns `false`.
