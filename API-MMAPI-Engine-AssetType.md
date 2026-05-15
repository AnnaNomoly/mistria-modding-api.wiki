# API: MMAPI::Engine::AssetType

> [[API Reference|API-Reference]] / [[MMAPI::Engine|API-MMAPI-Engine]]

Represents the asset type values returned by GameMaker's `asset_get_type` builtin.

## Syntax

```cpp
enum class AssetType : int
{
    Unknown        = -1,
    Object         = 0,
    Sprite         = 1,
    Sound          = 2,
    Room           = 3,
    Tiles          = 4,
    Path           = 5,
    Script         = 6,
    Font           = 7,
    Timeline       = 8,
    Shader         = 9,
    AnimationCurve = 10,
    Sequence       = 11,
    ParticleSystem = 12,
};
```

## Usage

```cpp
YYTK::RValue asset = MMAPI::Engine::AssetGetIndex("spr_item_icon");
```

## Notes

`Unknown` is the sentinel value returned when the asset name does not resolve to a known asset.
