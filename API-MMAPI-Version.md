# API: MMAPI Version Constants

MMAPI exposes compile-time version constants for feature checks and diagnostic output.

## Syntax

```cpp
inline constexpr int         VersionMajor;
inline constexpr int         VersionMinor;
inline constexpr int         VersionPatch;
inline constexpr const char* VersionString;
```

## Usage

```cpp
MMAPI::Log::Info("MMAPI version: %s", MMAPI::VersionString);

if constexpr (MMAPI::VersionMajor == 0 && MMAPI::VersionMinor >= 1)
{
    // Use APIs available in MMAPI 0.1.x.
}
```

## Constants

| Constant | Description |
| -------- | ----------- |
| `MMAPI::VersionMajor` | Major version number. |
| `MMAPI::VersionMinor` | Minor version number. |
| `MMAPI::VersionPatch` | Patch version number. |
| `MMAPI::VersionString` | Full version string. |

## Notes

The version constants are mirrored by the NuGet package version.
