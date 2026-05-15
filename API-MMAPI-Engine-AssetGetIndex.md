# API: MMAPI::Engine::AssetGetIndex

> [[API Reference|API-Reference]] / [[MMAPI::Engine|API-MMAPI-Engine]]

Gets a GML asset index by asset name.

## Syntax

```cpp
YYTK::RValue AssetGetIndex(const std::string& asset_name);
```

## Parameters

#### asset_name

The GML asset name to look up.

## Usage

```cpp
YYTK::RValue sound_index = MMAPI::Engine::AssetGetIndex("snd_UITrashItem");
```

## Return Value

Returns the asset index as a `YYTK::RValue`.
