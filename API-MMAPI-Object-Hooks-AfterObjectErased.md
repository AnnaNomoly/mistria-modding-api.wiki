# API: MMAPI::Object::Hooks::AfterObjectErased

> [[API Reference|API-Reference]] / [[MMAPI::Object|API-MMAPI-Object]]

Registers a callback that runs after the game erases an object renderer (e.g., the player picks up placed furniture and the game removes its on-screen renderer). Use `ctx.GetObjectId()` to filter by object type and `ctx.GetTopLeftPosition()` to read where it was. Pairs with AfterFurniturePlaced for furniture-lifecycle tracking.

## Syntax

```cpp
MMAPI::Status AfterObjectErased(
    void(*callback)(MMAPI::Object::ObjectErasedContext&)
);
```

## Context

The callback receives [[MMAPI::Object::ObjectErasedContext|API-MMAPI-Object-ObjectErasedContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetObject()` | Returns the object renderer struct passed to `erase_object_renderer`. |
| `ctx.GetObjectId()` | Returns the erased object ID, or `-1` if unavailable. |
| `ctx.GetTopLeftPosition()` | Returns the erased object's top-left tile position, or `std::nullopt` if unavailable. |

## Usage

```cpp
MMAPI::Object::Hooks::AfterObjectErased(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Object::Enable()`.

## Notes

This hook uses a context struct. The callback receives a mutable [[MMAPI::Object::ObjectErasedContext|API-MMAPI-Object-ObjectErasedContext]] reference.
