# API: MMAPI::Object

Contains object lookup helpers and furniture/node hooks.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Object::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [`MMAPI::Object::Enable`](API-MMAPI-Object-Enable.md)

### Types And Contexts

- [`MMAPI::Object::BeforeFurniturePlacedContext`](API-MMAPI-Object-BeforeFurniturePlacedContext.md)
- [`MMAPI::Object::FurniturePlacedContext`](API-MMAPI-Object-FurniturePlacedContext.md)
- [`MMAPI::Object::NodeRendererSetSpriteContext`](API-MMAPI-Object-NodeRendererSetSpriteContext.md)
- [`MMAPI::Object::ObjectErasedContext`](API-MMAPI-Object-ObjectErasedContext.md)

### Hooks

- [`MMAPI::Object::Hooks::AfterFurniturePlaced`](API-MMAPI-Object-Hooks-AfterFurniturePlaced.md)
- [`MMAPI::Object::Hooks::AfterObjectErased`](API-MMAPI-Object-Hooks-AfterObjectErased.md)
- [`MMAPI::Object::Hooks::BeforeFurniturePlaced`](API-MMAPI-Object-Hooks-BeforeFurniturePlaced.md)
- [`MMAPI::Object::Hooks::BeforeNodeRendererSetSprite`](API-MMAPI-Object-Hooks-BeforeNodeRendererSetSprite.md)

### Functions

- [`MMAPI::Object::GetCategoryIdFromInternalName`](API-MMAPI-Object-GetCategoryIdFromInternalName.md)
- [`MMAPI::Object::GetInternalName`](API-MMAPI-Object-GetInternalName.md)

