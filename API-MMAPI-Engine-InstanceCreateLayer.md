# API: MMAPI::Engine::InstanceCreateLayer

> [[API Reference|API-Reference]] / [[MMAPI::Engine|API-MMAPI-Engine]]

Creates an instance of a GameMaker object on a layer.

## Syntax

```cpp
YYTK::RValue InstanceCreateLayer(
    double x,
    double y,
    const std::string& layer_name,
    const std::string& object_name
);
```

## Parameters

#### x, y

The room coordinates to spawn the instance at.

#### layer_name

The GameMaker layer name to spawn on.

#### object_name

The GameMaker object asset name.

## Usage

```cpp
YYTK::RValue instance = MMAPI::Engine::InstanceCreateLayer(
    320,
    180,
    "Instances",
    "obj_example"
);
```

## Return Value

The newly created instance as a `YYTK::RValue`.
