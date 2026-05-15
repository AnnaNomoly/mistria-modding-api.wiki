# API: MMAPI::ModSave::Delete

> [[API Reference|API-Reference]] / [[MMAPI::ModSave|API-MMAPI-ModSave]]

Deletes this mod's per-save data file.

## Syntax

```cpp
void Delete(const std::string& save_prefix);
```

## Parameters

#### save_prefix

The stable save identifier for the current save slot.

## Usage

```cpp
MMAPI::ModSave::Delete(save_prefix);
```

## Return Value

This function does not return a value.

## Notes

This function does nothing when the path is unavailable or the file does not exist.
