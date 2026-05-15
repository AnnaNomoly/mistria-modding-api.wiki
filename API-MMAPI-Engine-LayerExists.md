# API: MMAPI::Engine::LayerExists

> [[API Reference|API-Reference]] / [[MMAPI::Engine|API-MMAPI-Engine]]

Returns whether a GameMaker layer exists in the current room.

## Syntax

```cpp
bool LayerExists(const std::string& layer_name);
```

## Parameters

#### layer_name

The GameMaker layer name.

## Usage

```cpp
if (MMAPI::Engine::LayerExists("Instances"))
{
    MMAPI::Log::Info("Layer is available.");
}
```

## Return Value

`true` if the layer exists; otherwise `false`.
