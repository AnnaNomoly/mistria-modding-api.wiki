# API: MMAPI::Math::GetDistance

> [[API Reference|API-Reference]] / [[MMAPI::Math|API-MMAPI-Math]]

Returns the distance between two points.

## Syntax

```cpp
double GetDistance(double x1, double y1, double x2, double y2);
```

## Parameters

#### x1

The X coordinate of the first point.

#### y1

The Y coordinate of the first point.

#### x2

The X coordinate of the second point.

#### y2

The Y coordinate of the second point.

## Usage

```cpp
double distance = MMAPI::Math::GetDistance(x1, y1, x2, y2);
```

## Return Value

Returns the distance between the two points.

## Notes

This helper is backed by GameMaker's `point_distance` built-in.
