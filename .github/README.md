# Recoil-VR

A fork of the [Recoil engine](https://github.com/beyond-all-reason/RecoilEngine) that adds **OpenXR (PC VR) support**. It is built for [Zero-K](https://zero-k.info), played as a miniature battlefield on a table in front of you, with motion controllers. The VR changes are on the **`vr` branch**. The other branches mirror upstream.

> **Status:** a personal hobby project, in early testing. It isn't a release and isn't supported by the Recoil or Zero-K teams. Work on the code is AI-assisted (Claude).
>
> **Not reviewed yet:** the code is published so anyone can look at it, but it hasn't been hand-reviewed yet, and nothing has been offered upstream. Treat it as a work in progress. The game side, with its review status, is [Zero-K-VR](https://github.com/justinbaileynes1987/Zero-K-VR).

## What it does

- **Stereo table view.** The whole map is a miniature on a table, drawn for each eye from the tracked head pose. You can grab, move, turn and zoom the table with the controllers.
- **Controllers as the mouse.** The pointer ray clicks, selects and gives orders on the table. The other hand holds Shift, Ctrl and Alt. Units and icons are picked along the ray, as the headset shows them.
- **UI panels in the headset.** RmlUi documents from Lua are rendered to their own compositor layers (a command bar, a hand-held panel, a menu in front of you). The desktop frame shows as a big TV on the wall behind the table.
- **A small Lua API** for unsynced widgets (`Spring.GetVRControllers`, `GetVRView`, `SetVRPanels`, `VRHaptic` and a few more), so the game-specific UI can be written in Lua.

The Zero-K VR UI itself is LuaUI and LuaMenu widgets, in [Zero-K-VR](https://github.com/justinbaileynes1987/Zero-K-VR) (`vr` branch).

## What it doesn't change

- **Nothing synced.** There are no changes to `rts/Sim/`, synced Lua or anything that affects the simulation. It's built with the official toolchain (`docker-build-v2`).
- **Cross-play stays intact.** A VR player can play with desktop players on the stock engine. This is checked by recording games on this build and replaying them on the stock engine, and by running live games with one stock client and one VR client, with no sync errors.
- **With VR off, it behaves like the normal engine.** The VR code builds only with `-DENABLE_OPENXR=ON` and runs only with `VREnable = 1`. The one exception is a fix in all builds: RmlUi images now load with premultiplied alpha, which matches the renderer's blend.

## Building

As for upstream (see `AGENTS.md` and `docker-build-v2/`), plus two CMake options:

- `-DENABLE_OPENXR=ON`: builds `spring.exe` (engine-legacy) with OpenXR. Windows only for now. The Khronos OpenXR loader is a submodule (`rts/lib/openxr`) and is linked in statically.
- `-DSYNC_VERSION_OVERRIDE=2026.07.04`: makes the build report that release as its sync version, so it can join games with the stock engine. The real git version stays in `--version` and the log. This is only valid because the simulation is untouched.

Settings: `VREnable = 1` in `springsettings.cfg` turns VR on. Every VR line in `infolog.txt` starts with `[VR]`.

## Where the code is

| Path | What |
|---|---|
| `rts/Rendering/VR/` | All new: the OpenXR session and frame loop, per-eye drawing, panels (`VRManager`), controller input (`VRInput`), the pointer (`VRPointer`), the Lua API (`VRLua`), and shared state (`VRState.h`) |
| `rts/System/SpringApp.cpp`, `rts/Game/Game.cpp` | Hooks into the frame loop and the draw, behind `#ifdef ENABLE_OPENXR` |
| `rts/Game/Camera.*` | A per-eye view and projection override, inactive unless VR sets it |
| `rts/Game/TraceRay.cpp` | Pointer picking along the controller ray (`GuiTraceRay`, the UI's picking, not the sim's) |
| `rts/Game/SelectedUnitsHandler.cpp`, `rts/Game/UI/*` | "In view" selection uses the headset's view while VR runs |
| `rts/Rendering/` (units, features, ground, world) | Small checks during eye passes (icons, fades, mip levels) |
| `rts/Lua/LuaMenu.*`, `rts/Rml/Backends/` | RmlUi shared between LuaMenu and LuaUI, and rendered for the headset |

## Licence

GPL v2 or later, as upstream (see `LICENSE`). The OpenXR loader is Apache 2.0 (`rts/lib/openxr/LICENSE`).
