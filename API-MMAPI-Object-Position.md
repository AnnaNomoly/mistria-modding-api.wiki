# API: MMAPI::Object::Position

> [[API Reference|API-Reference]] / [[MMAPI::Object|API-MMAPI-Object]]

Stores a tile position for an object or furniture node.

## Syntax

```cpp
struct Position
{
    int x = 0;
    int y = 0;
};
```

## Members

#### x

The X tile position.

#### y

The Y tile position.

## Usage

```cpp
auto position = MMAPI::Object::GetTopLeftPosition(object);
if (position)
{
    MMAPI::Log::Info("Object at %d, %d", position->x, position->y);
}
```
