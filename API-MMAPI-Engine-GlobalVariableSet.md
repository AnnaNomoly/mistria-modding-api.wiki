# API: MMAPI::Engine::GlobalVariableSet

> [[API Reference|API-Reference]] / [[MMAPI::Engine|API-MMAPI-Engine]]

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
