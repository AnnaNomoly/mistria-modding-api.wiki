# API: MMAPI::Engine::DrawSprite

> [[API Reference|API-Reference]] / [[MMAPI::Engine|API-MMAPI-Engine]]

Draws a sprite from its asset index.

## Syntax

```cpp
void DrawSprite(YYTK::RValue sprite_asset, int subimg, double x, double y);
```

## Parameters

#### sprite_asset

The sprite asset index, usually from [[MMAPI::Engine::AssetGetIndex|API-MMAPI-Engine-AssetGetIndex]].

#### subimg

The sprite sub-image to draw. Pass `-1` to use the sprite's current animation frame.

#### x, y

The draw position in pixels.

## Usage

```cpp
YYTK::RValue sprite = MMAPI::Engine::AssetGetIndex("spr_item_icon");
MMAPI::Engine::DrawSprite(sprite, -1, 120, 80);
```
