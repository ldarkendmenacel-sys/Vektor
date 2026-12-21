<p align="center">
  <img src="./vektor-banner-1.0.svg" alt="Vektor Banner" width="100%" />
</p>

<p align="center">
  <img src="https://shields.io" alt="Platform Windows x64" />
  <img src="https://shields.io" alt="SHA-256 Verified Updates" />
</p>

# Vektor

Windows x64 runtime and Control Deck launcher (`Vektor.exe`) with portable save storage, curated hardware presets, live performance telemetry, and in-place GitHub release updates.

## Features
* **Control Deck (`Vektor.exe`):** Unified launcher for headline presets (`XSX`, `PS5 Pro`, `High End PC`, `Optimized`, plus expandable profiles), display, graphics, upscaling, performance, and maintenance tools.
* **Portable `data\` Storage:** Saves and title storage stay under `data\7952987A\` right next to `Vektor.exe` and are skipped during release updates so upgrades never overwrite saves.
* **In-Game Overlays:** Press `F9` to cycle the telemetry readout (`Hidden -> Compact -> Expanded -> Hidden`) and `F10` to open the settings drawer. Includes a fallback `F9` listener if another overlay claims global `F9`.
* **Runtime Toggles (`0.4.5`):** Built-in switches for **Vignette**, **Skip Intro**, **Dry Audio Reverb**, **Mouse Smoothing**, and **Cutscene FG Pause**.
* **In-Place Updater:** Available under the **Maintenance** tab (`Check & Update`), pulling the latest GitHub release `.zip` asset and checking the matching `.sha256` digest before extracting into the active Vektor directory.

## Quick Start
1. Extract `Vektor-0.4.5-win64.zip` into its own folder.
2. Launch `Vektor.exe` and select your game directory (`game_scarlett_master.exe`).
3. Pick a preset or tune settings in the Control Deck, then click **Play**.

## Folder Layout
* `Vektor.exe` - Compiled Control Deck launcher interface
* `bin\vektor-engine.exe` - Compiled Windows x64 runtime
* `bin\presets\launcher\` - Bundled hardware preset `.ini` profiles
* `data\7952987A\` - Portable saves, title storage, and `settings.ini`
* `update_vektor.ps1` / `update_repo.txt` - In-place GitHub release updater and target repository config
* `CREDITS.md` - Upstream community projects and third-party libraries

## Building from Source
Extract `Vektor-0.4.5-source.zip`, open a terminal inside `engine\`, and run:

```powershell
cargo build --release --bin vektor
