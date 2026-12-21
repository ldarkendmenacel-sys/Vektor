<p align="center">
  <img src="./vektor-banner-1.0.svg" alt="Vektor Control Deck Banner" width="100%" />
</p>

<p align="center">
  <b>Portable Windows x64 runtime &amp; Control Deck launcher</b><br/>
  Curated presets · Live telemetry &amp; tuning overlays · Isolated portable saves · SHA-256 verified updates
</p>

<p align="center">
  <a href="#quick-start">Quick Start</a> ·
  <a href="#control-deck">Control Deck</a> ·
  <a href="#presets--vram-targets">Presets</a> ·
  <a href="#in-game-controls">In-Game Controls</a> ·
  <a href="#folder-layout">Folder Layout</a>
</p>

---

## Why Vektor

**Vektor** pairs the Windows x64 `bin\vektor-engine.exe` runtime with the frameless **Control Deck** launcher (`Vektor.exe`). Everything stays self-contained inside one portable folder so upgrades, preset experiments, and save imports never touch your existing saves or global system folders.

## Control Deck

| Section | What It Controls |
| :--- | :--- |
| **01 · Overview** | Headline presets (`XSX`, `PS5 Pro`, `High End PC`, `Optimized`, plus expandable profiles) and estimated VRAM pool |
| **02 · Display** | Resolution, frame rate cap, VSync, Tear-free Borderless, and window presentation |
| **03 · Graphics** | Global Illumination (up to `Ultra`), ray-traced sun and local shadows, volumetric fog, and post-processing |
| **04 · Upscaling** | Temporal upscaling, Ray Reconstruction, DLSS Model Preset `M`, and DLSS 5 Neural Rendering |
| **05 · Performance** | Multi-threaded command lists, texture streaming, Reflex markers, and Frame Generation pacing |
| **06 · Saves & Mods** | Portable `data\7952987A\` storage management and mod loadouts |
| **07 · System** | Runtime hooks, diagnostics, and environment status |
| **08 · Maintenance** | Pipeline prewarming, cache/game folder shortcuts, `.bak`-safe save imports, and one-click GitHub updates |

## Presets & VRAM Targets

| Preset | Profile Focus |
| :--- | :--- |
| **XSX** | Console-parity 1440p pacing and balanced ray-tracing budgets |
| **PS5 Pro** | Enhanced reflection and Global Illumination budgets for 12–16 GB GPUs |
| **High End PC** | Extended shadow cascades, bounce lighting, and draw distance |
| **Optimized** | Balanced frame-time consistency across busy streets and driving |

Expand **Show all** on the Overview screen to switch into `Potato`, `Low`, `Medium`, `Ultra`, and `Cinematic`. Presets leave your personal Frame Generation, sharpening, depth of field, motion blur, and vignette choices intact.

## In-Game Controls

| Key | Action |
| :--- | :--- |
| `F9` | Cycle telemetry overlay (`Hidden` → `Compact` → `Expanded` → `Hidden`) with fallback listener support |
| `F10` | Open the live in-game settings drawer (changes sync back into the launcher via `settings.ini`) |
| `F6` | Release mouse cursor |

<details>
<summary><b>Runtime &amp; Engine Highlights (v0.1.7-experimental)</b></summary>

- **Foxhound Ray Reconstruction:** Improved water and glass surfaces, less smearing on moving cars, skin lighting guide with the Beer VRAM leak fix, full-rate sun shadows when RR is active, and full-resolution reflections across all Global Illumination levels.
- **CPU &amp; Streaming:** Multi-threaded command-list recording, faster texture decoding, automatic texture-streaming cap when GPU VRAM is below a preset target, and draw-record crash guard for dense scenes.
- **Visual &amp; Audio Fixes:** Streetlight/point-light local shadow fixes on NVIDIA GPUs, volumetric fog noise fixes, built-in Dynamic Weather / Rain Fix, and stereo audio fallback if spatial audio fails.
- **Standalone DLSS 5 Native:** Mode, Working Resolution, and Neural Model controls without ReShade (automatically paused while HDR is active).

</details>

## Quick Start

1. Extract the release `.zip` into its own folder.
2. Launch `Vektor.exe` and point it at your game folder (`game_scarlett_master.exe`).
3. Pick a baseline preset on **Overview**, adjust any options you want, and hit **PLAY**.

## Folder Layout

```text
Vektor/
├── Vektor.exe                 # Control Deck launcher
├── update_vektor.ps1          # In-place GitHub release updater (SHA-256 verified)
├── update_repo.txt            # Target owner/repo slug for release checks
├── bin/
│   ├── vektor-engine.exe      # Windows x64 runtime
│   └── presets/launcher/      # Bundled hardware preset .ini profiles
├── data/
│   └── 7952987A/              # Portable saves, title storage, and settings.ini (kept across updates)
└── CREDITS.md                 # Upstream projects and third-party libraries
