# API: MMAPI::Instance::IsNamed

> [[API Reference|API-Reference]] / [[MMAPI::Instance|API-MMAPI-Instance]]

Returns true if a YYTK instance's GML object name exactly matches the provided name.

## Syntax

```cpp
bool IsNamed(
    YYTK::CInstance* instance,
    std::string_view object_name
);
```

## Parameters

#### instance

The YYTK instance to check.

#### object_name

The exact GML object name to match.

## Usage

```cpp
if (MMAPI::Instance::IsNamed(self, "obj_adeline"))
{
    // This instance is obj_adeline.
}
```

## Return Value

Returns `true` when the instance is valid and its object name exactly matches `object_name`. Otherwise returns `false`.
