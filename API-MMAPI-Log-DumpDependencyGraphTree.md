# API: MMAPI::Log::DumpDependencyGraphTree

> [[API Reference|API-Reference]] / [[MMAPI::Log|API-MMAPI-Log]]

Writes MMAPI's recorded dependency graph to the file log in a tree format.

## Syntax

```cpp
void DumpDependencyGraphTree();
```

## Usage

Use this when debugging which MMAPI namespaces were enabled by a hook or helper.

> Enums: [[MMAPI::Log::Level|API-MMAPI-Log-Level]], [[MMAPI::Log::Sinks|API-MMAPI-Log-Sinks]]

```cpp
MMAPI::Log::SetLevel(MMAPI::Log::Level::Trace);
MMAPI::Log::SetSinks(MMAPI::Log::Sinks::Console | MMAPI::Log::Sinks::File);

MMAPI::Log::DumpDependencyGraphTree();
```

## Return Value

This function does not return a value.

## Notes

Output is written to the file sink only and only when the active log level allows Trace messages.

The tree format expands dependencies depth-first. If a shared dependency has already been shown, the later entry is marked as already enabled.

Use [[DumpDependencyGraphFlat|API-MMAPI-Log-DumpDependencyGraphFlat]] when you only want each caller's direct dependencies.

Call this after your mod's MMAPI setup has finished so the dependency graph contains the modules and hooks you registered.
