# API: MMAPI::Object::Hooks::AfterFurniturePlaced

> [[API Reference|API-Reference]] / [[MMAPI::Object|API-MMAPI-Object]]

Registers a callback that runs after the game writes a placed piece of furniture into its location data (i.e., the player just placed furniture and it has been committed to the location's persistent state). Use `ctx.GetObjectId()` to filter by object type and `ctx.GetTopLeftPosition()` to read where it was placed.

## Syntax

```cpp
MMAPI::Status AfterFurniturePlaced(
    void(*callback)(MMAPI::Object::FurniturePlacedContext&)
);
```

## Context

The callback receives [[MMAPI::Object::FurniturePlacedContext|API-MMAPI-Object-FurniturePlacedContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetFurniture()` | Returns the placed furniture struct from the script result. |
| `ctx.GetObjectId()` | Returns the placed furniture object ID, or `-1` if unavailable. |
| `ctx.GetTopLeftPosition()` | Returns the placed furniture's top-left tile position, or `std::nullopt` if unavailable. |

## Usage

```cpp
MMAPI::Object::Hooks::AfterFurniturePlaced(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Object::Enable()`.

## Notes

This hook uses a context struct. The callback receives a mutable [[MMAPI::Object::FurniturePlacedContext|API-MMAPI-Object-FurniturePlacedContext]] reference.
