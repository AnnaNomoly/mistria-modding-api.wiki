# API: MMAPI::Engine::StructVariableRemove

> [[API Reference|API-Reference]] / [[MMAPI::Engine|API-MMAPI-Engine]]

Removes a named member from a GML struct.

## Syntax

    void StructVariableRemove(
        YYTK::RValue the_struct,
        const char*  variable_name
    );

## Parameters

#### the_struct

The GML struct to modify.

#### variable_name

The member name to remove.

## Return Value

This function does not return a value. If the member does not exist, no removal call is made.
