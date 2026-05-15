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
- [[MMAPI::Object::Position|API-MMAPI-Object-Position]]

### Hooks

- [[MMAPI::Object::Hooks::AfterFurniturePlaced|API-MMAPI-Object-Hooks-AfterFurniturePlaced]]
- [[MMAPI::Object::Hooks::AfterObjectErased|API-MMAPI-Object-Hooks-AfterObjectErased]]
- [[MMAPI::Object::Hooks::BeforeFurniturePlaced|API-MMAPI-Object-Hooks-BeforeFurniturePlaced]]
- [[MMAPI::Object::Hooks::BeforeNodeRendererSetSprite|API-MMAPI-Object-Hooks-BeforeNodeRendererSetSprite]]

### Functions

- [[MMAPI::Object::GetCategoryId|API-MMAPI-Object-GetCategoryId]]
- [[MMAPI::Object::GetCategoryIdFromInternalName|API-MMAPI-Object-GetCategoryIdFromInternalName]]
- [[MMAPI::Object::GetIdFromInternalName|API-MMAPI-Object-GetIdFromInternalName]]
- [[MMAPI::Object::GetInternalName|API-MMAPI-Object-GetInternalName]]
- [[MMAPI::Object::GetNode|API-MMAPI-Object-GetNode]]
- [[MMAPI::Object::GetNodeHitpoints|API-MMAPI-Object-GetNodeHitpoints]]
- [[MMAPI::Object::GetObjectId|API-MMAPI-Object-GetObjectId]]
- [[MMAPI::Object::GetPrototype|API-MMAPI-Object-GetPrototype]]
- [[MMAPI::Object::GetTopLeftPosition|API-MMAPI-Object-GetTopLeftPosition]]
- [[MMAPI::Object::HasNodeHitpoints|API-MMAPI-Object-HasNodeHitpoints]]
- [[MMAPI::Object::InternalNameContains|API-MMAPI-Object-InternalNameContains]]
- [[MMAPI::Object::IsInternalName|API-MMAPI-Object-IsInternalName]]
- [[MMAPI::Object::IsLadderCandidate|API-MMAPI-Object-IsLadderCandidate]]
- [[MMAPI::Object::SetNodeHitpoints|API-MMAPI-Object-SetNodeHitpoints]]

