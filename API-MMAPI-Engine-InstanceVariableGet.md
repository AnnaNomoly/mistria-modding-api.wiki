# API: MMAPI::Engine::InstanceVariableGet

> [[API Reference|API-Reference]] / [[MMAPI::Engine|API-MMAPI-Engine]]

Gets the value of a GameMaker built-in instance variable.

## Syntax

```cpp
YYTK::RValue InstanceVariableGet(YYTK::CInstance* instance, const char* variable_name);
```

## Parameters

#### instance

The instance to read from.

#### variable_name

The built-in variable name, such as `"x"`, `"y"`, `"sprite_index"`, or `"depth"`.

## Usage

```cpp
YYTK::RValue x = MMAPI::Engine::InstanceVariableGet(instance, "x");
```

## Return Value

The variable value as a `YYTK::RValue`.
