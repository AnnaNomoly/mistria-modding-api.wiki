# API: MMAPI::Object::IsLadderCandidate

> [[API Reference|API-Reference]] / [[MMAPI::Object|API-MMAPI-Object]]

Returns whether an object's prototype is marked as a ladder candidate.

## Syntax

```cpp
bool IsLadderCandidate(YYTK::RValue object_or_node);
bool IsLadderCandidate(YYTK::CInstance* instance);
```

## Parameters

#### object_or_node

The object, node, or object renderer value to inspect.

#### instance

The live object renderer instance to inspect.

## Usage

```cpp
if (MMAPI::Object::IsLadderCandidate(instance))
{
    MMAPI::Log::Info("This object can host a ladder.");
}
```

## Return Value

`true` if the prototype has `ladder_candidate` set; otherwise `false`.
