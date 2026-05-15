# API: MMAPI::Room::FindObjectPositions

> [[API Reference|API-Reference]] / [[MMAPI::Room|API-MMAPI-Room]]

Finds active room objects by internal object name.

## Syntax

```cpp
std::vector<MMAPI::Object::Position> FindObjectPositions(const std::string& internal_name);
```

## Parameters

#### internal_name

The exact internal object name to find.

## Usage

```cpp
std::vector<MMAPI::Object::Position> positions =
    MMAPI::Room::FindObjectPositions("obj_my_object");
```

## Return Value

Returns the top-left tile positions of matching active room objects. Returns an empty vector when no matching object is found or the object name cannot be resolved.

## Notes

This helper uses [[MMAPI::Object|API-MMAPI-Object]] object metadata and active room state.
