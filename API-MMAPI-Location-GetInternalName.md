# API: MMAPI::Location::GetInternalName

> [[API Reference|API-Reference]] / [[MMAPI::Location|API-MMAPI-Location]]

Gets a location's internal name.

## Syntax

> Enum: [[MMAPI::Location::Ids|API-MMAPI-Location-Ids]]

```cpp
YYTK::RValue GetInternalName(MMAPI::Location::Ids location);
```

## Parameters

#### location

The location to resolve.

## Usage

> Enum: [[MMAPI::Location::Ids|API-MMAPI-Location-Ids]]

```cpp
YYTK::RValue name = MMAPI::Location::GetInternalName(MMAPI::Location::Ids::Beach);
if (name.m_Kind == YYTK::VALUE_STRING)
{
    MMAPI::Log::Info("Location: %s", name.ToString().c_str());
}
```

## Return Value

The location internal name as a `YYTK::RValue`, or an undefined `YYTK::RValue` if the location is out of bounds.
