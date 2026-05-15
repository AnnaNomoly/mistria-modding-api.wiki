# API: MMAPI::Engine::InstanceVariableSet

> [[API Reference|API-Reference]] / [[MMAPI::Engine|API-MMAPI-Engine]]

Sets the value of a GameMaker built-in instance variable.

## Syntax

```cpp
void InstanceVariableSet(
    YYTK::CInstance* instance,
    const char* variable_name,
    YYTK::RValue value
);
```

## Parameters

#### instance

The instance to modify.

#### variable_name

The built-in variable name, such as `"x"`, `"y"`, `"sprite_index"`, or `"image_speed"`.

#### value

The value to assign.

## Usage

```cpp
MMAPI::Engine::InstanceVariableSet(instance, "image_speed", 0.0);
```
