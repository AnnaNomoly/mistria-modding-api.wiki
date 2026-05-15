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

- [[MMAPI::Object::Enable|API-MMAPI-Object-Enable]]

### Types And Contexts

- [[MMAPI::Object::BeforeFurniturePlacedContext|API-MMAPI-Object-BeforeFurniturePlacedContext]]
- [[MMAPI::Object::FurniturePlacedContext|API-MMAPI-Object-FurniturePlacedContext]]
- [[MMAPI::Object::NodeRendererSetSpriteContext|API-MMAPI-Object-NodeRendererSetSpriteContext]]
- [[MMAPI::Object::ObjectErasedContext|API-MMAPI-Object-ObjectErasedContext]]

### Hooks

- [[MMAPI::Object::Hooks::AfterFurniturePlaced|API-MMAPI-Object-Hooks-AfterFurniturePlaced]]
- [[MMAPI::Object::Hooks::AfterObjectErased|API-MMAPI-Object-Hooks-AfterObjectErased]]
- [[MMAPI::Object::Hooks::BeforeFurniturePlaced|API-MMAPI-Object-Hooks-BeforeFurniturePlaced]]
- [[MMAPI::Object::Hooks::BeforeNodeRendererSetSprite|API-MMAPI-Object-Hooks-BeforeNodeRendererSetSprite]]

### Functions

- [[MMAPI::Object::GetCategoryIdFromInternalName|API-MMAPI-Object-GetCategoryIdFromInternalName]]
- [[MMAPI::Object::GetInternalName|API-MMAPI-Object-GetInternalName]]

