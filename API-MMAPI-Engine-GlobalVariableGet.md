# API: MMAPI::Engine::GlobalVariableGet

> [[API Reference|API-Reference]] / [[MMAPI::Engine|API-MMAPI-Engine]]

Gets the value of a GML global variable.

## Syntax

    YYTK::RValue GlobalVariableGet(
        const char* variable_name
    );

## Parameters

#### variable_name

The global variable name to retrieve.

## Return Value

The current value of the global variable as a `YYTK::RValue`.
