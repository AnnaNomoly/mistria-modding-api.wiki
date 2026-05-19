# API: MMAPI::Object::Hooks::BeforeFurniturePlaced

> [[API Reference|API-Reference]] / [[MMAPI::Object|API-MMAPI-Object]]

Registers a callback that runs before the game writes a placed piece of furniture into its location data, fires for every placement attempt. Use `ctx.Cancel()` to prevent the placement (e.g. to enforce a max count of a custom object per save). Use `ctx.GetObjectId()` to filter by object type before deciding whether to cancel.

## Syntax

```cpp
MMAPI::Status BeforeFurniturePlaced(
    void(*callback)(MMAPI::Object::BeforeFurniturePlacedContext&)
);
```

## Context

The callback receives [[MMAPI::Object::BeforeFurniturePlacedContext|API-MMAPI-Object-BeforeFurniturePlacedContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetFurniture()` | Returns the furniture struct passed to `write_furniture_to_location`. |
| `ctx.GetObjectId()` | Returns the furniture object ID, or `-1` if unavailable. |
| `ctx.GetTopLeftPosition()` | Returns the furniture's top-left tile position, or `std::nullopt` if unavailable. |
| `ctx.Cancel()` | Prevents the placement from being committed. |

## Usage

```cpp
MMAPI::Object::Hooks::BeforeFurniturePlaced(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Object::Enable()`.

## Notes

This hook uses a context struct. The callback receives a mutable [[MMAPI::Object::BeforeFurniturePlacedContext|API-MMAPI-Object-BeforeFurniturePlacedContext]] reference.
