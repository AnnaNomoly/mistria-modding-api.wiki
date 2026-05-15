# API: MMAPI::Engine::StructVariableSet

> [[API Reference|API-Reference]] / [[MMAPI::Engine|API-MMAPI-Engine]]

Sets a named member on a GML struct to the given value.

## Syntax

    YYTK::RValue StructVariableSet(
        YYTK::RValue the_struct,
        const char*  variable_name,
        YYTK::RValue value
    );

## Parameters

#### the_struct

The GML struct to write to.

#### variable_name

The member name to set.

#### value

The value to assign.

## Return Value

The `YYTK::RValue` returned by the underlying `struct_set` GML builtin.
