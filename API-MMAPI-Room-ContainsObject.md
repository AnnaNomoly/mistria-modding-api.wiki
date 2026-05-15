# API: MMAPI::Room::ContainsObject

> [[API Reference|API-Reference]] / [[MMAPI::Room|API-MMAPI-Room]]

Checks whether the current room contains an active object.

## Syntax

```cpp
bool ContainsObject(const std::string& internal_name);
```

## Parameters

#### internal_name

The exact internal object name to find.

## Usage

```cpp
if (MMAPI::Room::ContainsObject("obj_my_object"))
{
    // The current room contains this object.
}
```

## Return Value

Returns `true` if the object is present in the current room. Returns `false` otherwise.
