# Quick Start

The fastest way to start an MMAPI mod is to build the included `ExampleMod` project, load it with MOMI, and then edit it into your own mod.

`ExampleMod` is a working YYTK/Aurie DLL mod that uses MMAPI to print a small status table after room changes. It is intentionally conservative about timing: `AfterGameActive` only flips a readiness flag, and the actual game-state reads happen later from `Location::Hooks::AfterGoToRoom`.

## Requirements

- Fields of Mistria with Aurie, YYToolkit, and MOMI.
- Visual Studio 2022 with the **Desktop development with C++** workload installed.
- The MMAPI repo on disk, including the `ExampleMod` folder.
- The NuGet package restore for `ExampleMod` completed. The project references the native `MMAPI` package from `packages.config`.

> [!TIP]
> MOMI will automatically install Aurie and YYTK if a mod requiring them is selected during mod installation.

## Open ExampleMod

Open this solution in Visual Studio:

```text
MMAPI/ExampleMod/ExampleMod.sln
```

The project is already configured for `x64` builds.

The main source file is:

```text
MMAPI/ExampleMod/source/ModuleMain.cpp
```

## Choose A Build

Use the Visual Studio configuration dropdowns to choose:

| Configuration | Use When |
| ------------- | -------- |
| `Debug` `x64` | You want to attach the debugger to `FieldsOfMistria.exe`, set breakpoints, and step through your mod or MMAPI headers. Optimizations are disabled, so the DLL is larger but much easier to debug. |
| `Release` `x64` | You want a smaller optimized DLL for regular play. This builds for maximum speed, but the debugger will not be able to see everything clearly. |

For first-time setup, use `Debug` `x64`.

## Build The DLL

In Visual Studio:

1. Select `Build > Build Solution`.
2. Wait for `ExampleMod.dll` to be produced.
3. Find the DLL under the matching output folder:

```text
MMAPI/ExampleMod/x64/Debug/ExampleMod.dll
MMAPI/ExampleMod/x64/Release/ExampleMod.dll
```

## Manually Install The Mod

Copy the built DLL into MOMI's YYTK mod folder for Fields of Mistria:

```text
Fields of Mistria/mods/aurie/MOMI/mods/ExampleMod.dll
```

Start the game. YYTK should pick up the DLL on launch.

> [!IMPORTANT]
> Manually installing the mod this way assumes MOMI has already installed Aurie and YYTK.

## Check The Logs

`ExampleMod` enables MMAPI logging at `TRACE` level with both Console and File sinks. The log file is created automatically at:

```text
Fields of Mistria/mod_data/ExampleMod/logs/MMAPI-ExampleMod.log
```

Use this file to confirm the mod loaded, MMAPI initialized, and hooks registered successfully. `TRACE` messages are file-only, so the log file is the best place to inspect detailed MMAPI behavior.

The Console sink prints live MMAPI messages while the game is running. The File sink writes timestamped entries to disk, including `TRACE` dependency details. For `ExampleMod`, the file log should look like this near startup:

```text
2026-05-18 14:47:08.428 [INFO ] >>> Using MMAPI version 0.1.0 <<<
2026-05-18 14:47:08.428 [DEBUG] MMAPI::Game::Enable() called
2026-05-18 14:47:08.428 [TRACE] MMAPI::Game -> MMAPI::Instance
2026-05-18 14:47:08.428 [DEBUG] MMAPI::Instance::Enable() called
2026-05-18 14:47:08.429 [TRACE] MMAPI::Instance -> MMAPI::Weather
2026-05-18 14:47:08.429 [DEBUG] MMAPI::Weather::Enable() called
```

After loading a save, change rooms. The sample logs a status table with location, calendar, weather, and player values on each room transition after the game becomes active.

## Debug The Mod

For debugging:

1. Build `Debug` `x64`.
2. Copy the Debug DLL into MOMI's YYTK mod folder.
3. Start Fields of Mistria.
4. In Visual Studio, use `Debug > Attach to Process...`.
5. Attach to `FieldsOfMistria.exe`.
6. Set breakpoints in your mod source.

Debug builds also let you step into MMAPI's header-only code, which is useful when learning how a helper or hook works.

## Start Editing

`ExampleMod` is a normal YYTK/Aurie DLL mod that includes MMAPI:

```cpp
#include <MMAPI/MMAPI.hpp>
```

The important startup pattern is:

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "ExampleMod", "1.0.0");
```

The sample does this in `ModuleInitialize`:

```cpp
MMAPI::Log::SetSinks(MMAPI::Log::Sinks::Console | MMAPI::Log::Sinks::File);
MMAPI::Log::SetLevel(MMAPI::Log::Level::Trace);

MMAPI::Initialize(module_interface, global_instance, g_ArSelfModule, MOD_NAME, VERSION);

MMAPI::Game::Enable();
MMAPI::Player::Enable();
MMAPI::Calendar::Enable();
MMAPI::Weather::Enable();
MMAPI::Location::Enable();

MMAPI::Game::Hooks::AfterGameActive(OnGameActive);
MMAPI::Location::Hooks::AfterGoToRoom(OnAfterGoToRoom);
```

After initialization, enable the MMAPI modules you use or register hooks, which enable their modules automatically.

`OnGameActive` deliberately avoids broad game-state reads. It only records that the game-active boundary has been reached. `OnAfterGoToRoom` checks that flag and then reads location, calendar, weather, and player state during normal gameplay timing.

When you turn `ExampleMod` into your own mod, update the mod name and version passed to `MMAPI::Initialize`. That name controls the mod data folder used by MMAPI file logging as well as the log prefix.

## Next Steps

- Read [[MMAPI::Initialize|API-MMAPI-Initialize]] for startup requirements.
- Read [[MMAPI::Log|API-MMAPI-Log]] for log sinks and levels.
- Browse the [[API Reference|API-Reference]] when you need a namespace, helper, hook, or context type.
