# API: MMAPI::Log::DumpDependencyGraphFlat

> [[API Reference|API-Reference]] / [[MMAPI::Log|API-MMAPI-Log]]

Writes MMAPI's recorded dependency graph to the file log in a flat format.

## Syntax

```cpp
void DumpDependencyGraphFlat();
```

## Usage

Use this when you want to see each caller and the MMAPI namespaces it enabled directly.

> Enums: [[MMAPI::Log::Level|API-MMAPI-Log-Level]], [[MMAPI::Log::Sinks|API-MMAPI-Log-Sinks]]

```cpp
MMAPI::Log::SetLevel(MMAPI::Log::Level::Trace);
MMAPI::Log::SetSinks(MMAPI::Log::Sinks::Console | MMAPI::Log::Sinks::File);

MMAPI::Log::DumpDependencyGraphFlat();
```

## Return Value

This function does not return a value.

## Notes

Output is written to the file sink only and only when the active log level allows Trace messages.

The flat format is useful for a compact audit of direct dependencies. Use [[DumpDependencyGraphTree|API-MMAPI-Log-DumpDependencyGraphTree]] when you want to see the full cascade.

Call this after your mod's MMAPI setup has finished so the dependency graph contains the modules and hooks you registered.
