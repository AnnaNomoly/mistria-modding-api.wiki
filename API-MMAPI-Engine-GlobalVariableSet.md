# API: MMAPI::Engine::GlobalVariableSet

Sets a GML global variable to the given value.

## Syntax

    YYTK::RValue GlobalVariableSet(
        const char*  variable_name,
        YYTK::RValue value
    );

## Parameters

#### variable_name

The global variable name to set.

#### value

The value to assign.

## Return Value

The `YYTK::RValue` returned by the underlying `variable_global_set` GML builtin.
