# API: MMAPI::Config

Contains small JSON configuration helpers for mod settings files.

## Header

```cpp
#include <MMAPI/Config.hpp>
```

## Setup

This namespace does not expose `Enable()`. Use it directly after including the header.

This header requires `nlohmann/json.hpp` and is intentionally not included by `<MMAPI/MMAPI.hpp>`.

## Pages

### Functions

- [[MMAPI::Config::GetConfigPath|API-MMAPI-Config-GetConfigPath]]
- [[MMAPI::Config::Load|API-MMAPI-Config-Load]]
- [[MMAPI::Config::Save|API-MMAPI-Config-Save]]
- [[MMAPI::Config::GetValue|API-MMAPI-Config-GetValue]]

