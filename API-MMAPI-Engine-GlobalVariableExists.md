# API: MMAPI::Engine::GlobalVariableExists

Namespace: [[MMAPI::Engine|API-MMAPI-Engine]]

Returns whether the named GML global variable has been declared.

## Syntax

    bool GlobalVariableExists(
        const char* variable_name
    );

## Parameters

#### variable_name

The global variable name to check.

## Return Value

Returns `true` if the global variable exists; otherwise returns `false`.
