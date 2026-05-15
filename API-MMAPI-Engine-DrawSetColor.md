# API: MMAPI::Engine::DrawSetColor

> [[API Reference|API-Reference]] / [[MMAPI::Engine|API-MMAPI-Engine]]

Sets the active GameMaker draw color.

## Syntax

```cpp
void DrawSetColor(int color);
```

## Parameters

#### color

The GM-format color integer. GameMaker colors use byte order `0xBBGGRR`.

## Usage

```cpp
MMAPI::Engine::DrawSetColor(0x00FF00);
```

## Notes

Subsequent draw calls use this color until it changes again.
