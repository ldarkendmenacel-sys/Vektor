Vektor

Vektor is a Windows x64 Xbox Series X emulator pairing the custom runtime (bin\larp.exe) with the Vektor Control Deck launcher (Vektor.exe), custom in-game telemetry and tuning overlays, benchmark logging, and SHA-256 verified updates.

Features

• Control Deck Launcher: Chamfered dark UI with hardware vendor detection (NVIDIA, AMD, Intel), live CPU and RAM readouts, sidebar version badge (v0.2.0), clickable settings snapshot tiles, and live PLAY / RUNNING process state.
• Clean Preset Switching: Switch between PS5 Pro, XSX, Series S, High End PC, Default, and Low-End (6 GB) with full-file replacement on data\7952987A\settings.ini so leftover overrides from higher presets do not inflate VRAM.
• In-Game Telemetry Blade (F9): Cycles between Compact, Expanded, and hidden views with live FPS, frame times, CPU/RAM metrics, and dedicated VRAM readouts.
• In-Game Tuning Drawer (F10): Slide-out right-side drawer with pinned preset buttons, Q/E tab cycling, Esc close, and border highlights on settings modified from the active preset or requiring a restart.
• Benchmark CSV Logger (Shift+F9): Records frame times, average FPS, 1% / 0.1% lows, and peak dedicated VRAM into timestamped CSV files under logs\bench-*.csv.
• Built-In Tools (Controls, Rollback, Diagnostics): Rebind controls.ini entries directly in the launcher, restore prior snapshots from backups\pre-*, or export logs, config files, and hardware specs into logs\vektor-diagnostics-*.zip.
• Verified Auto-Updater: Checks GitHub Releases on boot, locks the launcher with a progress window until updated, verifies Vektor-0.2.0-win64.zip.sha256 before extraction, and backs up prior binaries automatically.

Requirements

• Windows 10 or Windows 11 (64-bit)
• Dedicated GPU with current drivers (6 GB VRAM minimum for Low-End (6 GB), 12 GB+ recommended for higher presets)

Quick Start

1. Open the Releases page on ldarkendmenacel-sys/Vektor and download Vektor-0.2.0-win64.zip.
2. Extract the archive into a normal folder (avoid Program Files).
3. Run Vektor.exe, pick a tuning profile on Overview, and click PLAY.

Release Assets

• Vektor-0.2.0-win64.zip — Full Windows x64 emulator and launcher bundle
• Vektor-launcher-0.2.0.zip — Lightweight launcher-only bundle (Vektor.exe, scripts, icon, version.txt, and assets\)
• Vektor-0.2.0-win64.zip.sha256 — SHA-256 digest checked before extracting updates

Files Preserved Across Updates

Updating in place leaves user data and local configuration untouched:
• data\ (including data\7952987A\settings.ini)
• controls.ini
• vektor-state.json
• update-url.txt

Hotkeys

• F9 — Cycle telemetry blade (Compact, Expanded, hidden)
• Shift+F9 — Start or stop benchmark CSV recording
• F10 — Toggle the right-side tuning drawer
• Q / E — Switch tabs while inside the F10 drawer
• Esc — Close the F10 drawer

Bug Reports & Community

When filing an issue or posting in #bug-reports on the Vektor Fluxer server, include your version tag from the top-left pill, your GPU and CPU model, steps to reproduce, and the archive exported by the Diagnostics button. Do not share copyrighted game dumps, BIOS files, or private keys.
