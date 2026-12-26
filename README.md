# Lumen Linux engine

The source of the Android game engine that the Lumen Launcher for Linux uses to run Minecraft Bedrock from Google Play.

It is [mcpelauncher](https://github.com/minecraft-linux/mcpelauncher-manifest) by the minecraft-linux project (version
1.8.8, commit `d79e136`) with the changes below. All credit for the engine goes to that project. This is not an official
release of it: please report problems with this version to Lumen, not to them.

The game is not part of this repository, and neither is the Lumen client.

## Changes to mcpelauncher (December 2026)

All in `linux/flatpak/`:

| Patch | What it does |
|---|---|
| `mimalloc.patch`, first part of `overlay-and-version.patch` | uses [mimalloc](https://github.com/microsoft/mimalloc) 2.2.4 for the memory of the whole process |
| `overlay-and-version.patch` | no work for the engine's overlay while nothing of it is visible; sets `LUMEN_ENGINE_VERSION` for mods |
| `mouse-side-buttons.patch` | the side buttons of the mouse reach the game |
| `keyboard-layout-chat.patch` | typed characters follow the keyboard layout |
| `audio-stop.patch` | stopping and closing the sound output answers the game properly, so that leaving the game no longer crashes now and then |

In our tests (standing still, menu bar off) this gave 4 to 5% more FPS than the same engine without the first two patches. While
flying the difference was too small to measure.

## Build

`linux/flatpak/lumen-engine.json` is a module for `flatpak-builder` (KDE 6.10 SDK with the LLVM 21 extension) and names every
source with its commit or checksum. See `linux/flatpak/README.md`.

Without Flatpak: clone mcpelauncher-manifest with its submodules at the commit named in that file, apply the patches in the listed
order in the listed folders, and build it with CMake and clang with the options listed there.

## Licence

GPL-3.0 (`LICENSE`), like mcpelauncher. Its components keep their own licences (several are MIT); mimalloc is MIT.
The build installs the licence texts of all of them next to the engine.

Minecraft is a trademark of Mojang Synergies AB. This project is not affiliated with Mojang or Microsoft.
