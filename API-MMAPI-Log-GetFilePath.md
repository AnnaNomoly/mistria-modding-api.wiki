# API: MMAPI::Log::GetFilePath

Returns the active MMAPI file log path.

## Syntax

```cpp
const std::filesystem::path& GetFilePath();
```

## Usage

```cpp
std::filesystem::path log_path = MMAPI::Log::GetFilePath();
MMAPI::Log::Debug("MMAPI file log path: %s", log_path.string().c_str());
```

## Return Value

Returns the current file log path.

## Notes

The default path is resolved lazily from the mod name set by [`MMAPI::Initialize`](API-MMAPI-Initialize.md). Before `Initialize`, this returns the custom path set by [`SetFilePath`](API-MMAPI-Log-SetFilePath.md), or an empty path if no custom path has been set.
