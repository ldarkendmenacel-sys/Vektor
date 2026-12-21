<div align="center">

<img src="docs/vektor-banner.svg" alt="VEKTOR Control Deck" width="100%" />

<br/>

![VEKTOR 1.0.0 Control Deck](assets/vektor-banner-1.0.svg)
[![Latest Release](https://img.shields.io/github/v/release/ldarkendmenacel-sys/Vektor?style=for-the-badge&label=release&color=E11D48&labelColor=0D0D14)](https://github.com/ldarkendmenacel-sys/Vektor/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/ldarkendmenacel-sys/Vektor/total?style=for-the-badge&label=downloads&color=FB7185&labelColor=0D0D14)](https://github.com/ldarkendmenacel-sys/Vektor/releases)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-1E293B?style=for-the-badge&labelColor=0D0D14)](https://github.com/ldarkendmenacel-sys/Vektor/releases/latest)
[![SHA-256 Verified Updates](https://img.shields.io/badge/updates-SHA--256%20verified-9F1239?style=for-the-badge&labelColor=0D0D14)](https://github.com/ldarkendmenacel-sys/Vektor/releases/latest)

<p><strong><a href="https://github.com/ldarkendmenacel-sys/Vektor/releases/latest">Download v0.4.0 (Win64)</a></strong> &nbsp;&#8226;&nbsp; <a href="https://github.com/ldarkendmenacel-sys/Vektor/releases">Release Archive</a> &nbsp;&#8226;&nbsp; <a href="https://github.com/ldarkendmenacel-sys/Vektor/issues/new">Report a Bug</a></p>

</div>

---

**Vektor** pairs the Windows x64 `bin\vektor-engine.exe` runtime with the portable **Control Deck** launcher (`Vektor.exe`), in-game telemetry and live tuning overlays (`F9` / `F10`), dedicated `Mods` and `Games` management pages, benchmark CSV capture, and SHA-256 verified auto-updates.

> **Bring your own game build:** No game files, BIOS dumps, or private keys are distributed in this repository or in release archives. Point Vektor to your own `game_scarlett_master.exe`.

## Inside Control Deck

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Dedicated <code>Mods</code> Page</h3>
      Drop <code>.dll</code> and <code>.asi</code> plugins into <code>mods\</code>, filter filenames live, flip plugins on or off with <code>.disabled</code> renaming, toggle <code>Safe Mode</code> (<code>LARP_NO_MODS=1</code>), and select a delegated <code>Plugin Host</code> (<code>LARP_PLUGIN_HOST</code>).
    </td>
    <td width="50%" valign="top">
      <h3>Multi-Title <code>Games</code> Library</h3>
      Register multiple <code>game_scarlett_master.exe</code> folders inside <code>games.json</code>, swap the active launch target written to <code>game-path.txt</code> with one click, and jump straight to any title folder.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><code>F9</code> Telemetry &amp; Benchmarks</h3>
      Cycle Compact, Expanded, and hidden overlay states with frame-time pacing graphs, dedicated VRAM tracking, active <code>frame_generation</code> FPS scaling, and <code>Shift+F9</code> CSV capture in <code>logs\bench-*.csv</code>.
    </td>
    <td width="50%" valign="top">
      <h3><code>F10</code> Tuning Drawer &amp; Guardrails</h3>
      Slide out interactive settings mid-session with <strong>Apply</strong> write-back to <code>data\7952987A\settings.ini</code>, one-click <strong>Reboot</strong>, key/controller rebinding (<strong>Controls</strong>), snapshot <strong>Rollback</strong>, 5-file <code>play.log</code> rotation, and zipped <strong>Diagnostics</strong>.
    </td>
  </tr>
</table>

## Tuning Profiles

Switching profiles replaces `data\7952987A\settings.ini` cleanly so leftover overrides from higher presets never inflate VRAM usage.

| Profile | Target Hardware | Focus |
| :--- | :--- | :--- |
| **`PS5 Pro`** | 12–16 GB VRAM GPUs | High-fidelity RT and balanced frame pacing |
| **`XSX`** | 12 GB+ VRAM GPUs | Series X parity baseline |
| **`Series S`** | 8–12 GB VRAM GPUs | Lighter RT footprint and tighter memory pools |
| **`High End PC`** | 16 GB+ VRAM GPUs | Pushed lighting, shadows, and draw budgets |
| **`Default`** | General baseline | Stock engine configuration defaults |
| **`Low-End (6 GB)`** | 6 GB VRAM GPUs | Reduced memory pools for entry dedicated cards |

## Quick Start

1. Download **`Vektor-0.4.0-win64.zip`** from the [latest release](https://github.com/ldarkendmenacel-sys/Vektor/releases/latest).
2. Extract into a standard writable folder (avoid `Program Files`).
3. Run **`Vektor.exe`** (Windows 10 / 11 x64 with current NVIDIA, AMD, or Intel GPU drivers).
4. Pick your `game_scarlett_master.exe` via **Select Game** or the **Games** page, select a profile on **Overview**, and press **PLAY**.

## Hotkeys

| Shortcut | Function |
| :--- | :--- |
| `F9` | Cycle telemetry overlay (Compact → Expanded → Hidden) |
| `Shift + F9` | Start or stop benchmark CSV recording (`logs\bench-*.csv`) |
| `F10` | Open or close the right-side tuning drawer |
| `Q` / `E` | Switch tabs inside the `F10` drawer |
| `Esc` | Close the `F10` drawer |

<details>
<summary><strong>Release Verification &amp; Files Kept Across Updates</strong></summary>
<br/>

Every release publishes two files: **`Vektor-0.4.0-win64.zip`** and **`Vektor-0.4.0-win64.zip.sha256`**. On boot, the updater verifies the SHA-256 digest before extracting and creates a rollback snapshot under `backups\pre-*`.

    data\                    # Per-title config (including data\7952987A\settings.ini)
    mods\                    # User .dll and .asi plugins (.disabled when toggled off)
    mods-config.json         # Safe Mode (LARP_NO_MODS=1) & Plugin Host selection
    controls.ini             # Custom keyboard and controller bindings
    game-path.txt            # Active game folder launched by PLAY
    games.json               # Registered game folders shown on the Games page
    vektor-state.json        # Launcher UI state
    update-url.txt           # Release feed endpoint

</details>

## Reporting Issues

Open an issue on [GitHub Issues](https://github.com/ldarkendmenacel-sys/Vektor/issues/new) with your version badge (`v0.4.0`), GPU and CPU model, reproduction steps, and the zip exported from the **Diagnostics** button (`logs\vektor-diagnostics-*.zip`).
