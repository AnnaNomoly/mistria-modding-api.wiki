# API: MMAPI::Engine::StructVariableGet

> [[API Reference|API-Reference]] / [[MMAPI::Engine|API-MMAPI-Engine]]

Gets the value of a named member from a GML struct.

## Syntax

    YYTK::RValue StructVariableGet(
        YYTK::RValue the_struct,
        const char*  variable_name
    );

## Parameters

#### the_struct

The GML struct to read from.

#### variable_name

The member name to retrieve.

## Return Value

The current value of the member as a `YYTK::RValue`. The underlying GML builtin returns `undefined` if the member does not exist.
