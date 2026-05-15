# API: MMAPI::ModSave::GetPath

> [[API Reference|API-Reference]] / [[MMAPI::ModSave|API-MMAPI-ModSave]]

Returns the per-save data path for the current mod.

## Syntax

```cpp
std::filesystem::path GetPath(const std::string& save_prefix);
```

## Parameters

#### save_prefix

The stable save identifier for the current save slot.

## Usage

```cpp
std::filesystem::path path = MMAPI::ModSave::GetPath(save_prefix);
```

## Return Value

Returns `<cwd>/mod_data/<mod_name>/<save_prefix>.json`. Returns an empty path if `save_prefix` is empty or MMAPI has not been initialized.

## Notes

The parent directory is created if it does not already exist.
