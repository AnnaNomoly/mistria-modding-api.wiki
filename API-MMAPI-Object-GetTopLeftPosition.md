# API: MMAPI::Object::GetTopLeftPosition

> [[API Reference|API-Reference]] / [[MMAPI::Object|API-MMAPI-Object]]

Gets the top-left tile position for an object or object renderer.

## Syntax

```cpp
std::optional<MMAPI::Object::Position> GetTopLeftPosition(YYTK::RValue object_or_node);
std::optional<MMAPI::Object::Position> GetTopLeftPosition(YYTK::CInstance* instance);
```

## Parameters

#### object_or_node

The object, node, or object renderer value to inspect.

#### instance

The live object renderer instance to inspect.

## Usage

```cpp
auto position = MMAPI::Object::GetTopLeftPosition(instance);
if (position)
{
    MMAPI::Log::Info("Top left: %d, %d", position->x, position->y);
}
```

## Return Value

The top-left tile position, or `std::nullopt` if the position cannot be resolved.
