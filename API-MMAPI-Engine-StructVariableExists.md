# API: MMAPI::Engine::StructVariableExists

> [[API Reference|API-Reference]] / [[MMAPI::Engine|API-MMAPI-Engine]]

Returns whether the named member exists on the given GML struct.

## Syntax

    bool StructVariableExists(
        YYTK::RValue the_struct,
        const char*  variable_name
    );

## Parameters

#### the_struct

The GML struct to query.

#### variable_name

The member name to check for.

## Return Value

Returns `true` if the member exists on the struct; otherwise returns `false`.
