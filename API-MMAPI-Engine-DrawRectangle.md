# API: MMAPI::Engine::DrawRectangle

> [[API Reference|API-Reference]] / [[MMAPI::Engine|API-MMAPI-Engine]]

Draws a filled or outlined rectangle.

## Syntax

```cpp
void DrawRectangle(
    int color,
    double x1,
    double y1,
    double x2,
    double y2,
    bool outline
);
```

## Parameters

#### color

The GM-format color integer.

#### x1, y1, x2, y2

The rectangle bounds in pixels.

#### outline

When `true`, draws only the rectangle border. When `false`, draws a filled rectangle.

## Usage

```cpp
MMAPI::Engine::DrawRectangle(0x0000FF, 16, 16, 96, 32, false);
```

## Notes

This helper calls [[MMAPI::Engine::DrawSetColor|API-MMAPI-Engine-DrawSetColor]] before drawing.
