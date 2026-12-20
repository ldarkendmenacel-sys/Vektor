<div align="center">

# VEKTOR

**Windows x64 Xbox Series X emulator runtime & Control Deck launcher**

[![Release](https://img.shields.io/badge/release-v0.4.0-E11D48?style=for-the-badge&labelColor=0D0D14)](https://github.com/ldarkendmenacel-sys/Vektor/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-1E293B?style=for-the-badge&labelColor=0D0D14)](https://github.com/ldarkendmenacel-sys/Vektor/releases/latest)
[![Verification](https://img.shields.io/badge/updates-SHA--256%20verified-FB7185?style=for-the-badge&labelColor=0D0D14)](https://github.com/ldarkendmenacel-sys/Vektor/releases/latest)

[Download Latest (`0.4.0`)](https://github.com/ldarkendmenacel-sys/Vektor/releases/latest) · [All Releases](https://github.com/ldarkendmenacel-sys/Vektor/releases) · [Report a Bug](https://github.com/ldarkendmenacel-sys/Vektor/issues)

</div>


---

Vektor pairs the `bin\vektor-engine.exe` runtime with the portable **Vektor Control Deck** (`Vektor.exe`), in-game telemetry and tuning overlays (`F9` / `F10`), dedicated `Mods` and `Games` management pages, benchmark CSV logging, and SHA-256 verified auto-updates.

> **Note:** No game files, dumps, BIOS images, or private keys are included. Bring your own `game_scarlett_master.exe`.

## Highlights (`v0.4.0`)

| Area | What it does |
| :--- | :--- |
| **Control Deck (`Vektor.exe`)** | Portable launcher with NVIDIA, AMD, and Intel vendor detection, live CPU/RAM readouts, split `Overview` dashboard, and hover-animated quick actions |
| **Tuning Profiles** | Clean full-file replacement on `data\7952987A\settings.ini` for `PS5 Pro`, `XSX`, `Series S`, `High End PC`, `Default`, and `Low-End (6 GB)` |
| **`Mods` Page** | Dedicated in-window page for `.dll` and `.asi` plugins inside `mods\` with search filtering, `.disabled` toggling, `Safe Mode` (`LARP_NO_MODS=1`), and `Plugin Host` (`LARP_PLUGIN_HOST`) selection |
| **`Games` Page** | Register multiple `game_scarlett_master.exe` folders in `games.json` and switch which build `PLAY` targets |
| **`F9` Telemetry Overlay** | Displays FPS (`frame_generation` scaled when enabled), frame-time graph, VRAM usage, and `Shift+F9` benchmark CSV recording |
| **`F10` Tuning Drawer** | Interactive slide-out drawer with preset pills, `Apply` write-back, and one-click `Reboot` |
| **Built-In Utilities** | Key/controller editor (`Controls`), snapshot restore (`Rollback`), 5-file `play.log` rotation, crash exit alerts, and zipped `Diagnostics` export |

## Quick Start

1. Download **`Vektor-0.4.0-win64.zip`** from the [latest GitHub release](https://github.com).
2. Extract the archive into a regular folder (avoid `Program Files`).
3. Launch **`Vektor.exe`**, select your `game_scarlett_master.exe` via **Select Game** or the **Games** page, pick a tuning profile on **Overview**, and click **PLAY**.

### Requirements

- **OS:** Windows 10 or Windows 11 (64-bit)
- **GPU:** Dedicated GPU with current drivers (6 GB VRAM minimum for `Low-End (6 GB)`, 12 GB+ recommended for higher profiles)

## Controls & Hotkeys

| Shortcut | Action |
| :--- | :--- |
| `F9` | Cycle telemetry overlay (Compact, Expanded, hidden) |
| `Shift + F9` | Start or stop benchmark CSV logging (`logs\bench-*.csv`) |
| `F10` | Toggle the right-side tuning drawer |
| `Q` / `E` | Switch tabs inside the `F10` drawer |
| `Esc` | Close the `F10` drawer |

## Release Assets & Preserved Files

Each release publishes two assets:

- `Vektor-0.4.0-win64.zip` — Full Windows x64 runtime and launcher bundle
- `Vektor-0.4.0-win64.zip.sha256` — SHA-256 digest checked automatically before updating

In-place updates keep your local configuration and user files untouched:

```text
data\                    # Per-title config (including data\7952987A\settings.ini)
mods\                    # Installed .dll / .asi plugins
mods-config.json         # Safe Mode and Plugin Host preferences
controls.ini             # Custom keyboard and controller bindings
game-path.txt            # Active game folder
games.json               # Saved game library entries
vektor-state.json        # Launcher state
update-url.txt           # Release feed URL
