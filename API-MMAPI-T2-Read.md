# API: MMAPI::T2::Read

> [[API Reference|API-Reference]] / [[MMAPI::T2|API-MMAPI-T2]]

Reads a value from the game's T2 database by key.

## Syntax

```cpp
YYTK::RValue Read(const std::string& key);
```

## Parameters

#### key

The T2 key to read.

## Usage

```cpp
YYTK::RValue has_met = MMAPI::T2::Read("celine_has_met");
if (has_met.m_Kind != YYTK::VALUE_UNDEFINED && has_met.ToBoolean())
{
    // Celine has been met.
}
```

> [!IMPORTANT]
> Requires [[MMAPI::T2::Enable|API-MMAPI-T2-Enable]] to have been called.

## Return Value

The T2 value as a `YYTK::RValue`, or an undefined `YYTK::RValue` if the required context is unavailable.
