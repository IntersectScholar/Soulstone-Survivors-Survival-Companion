# Soulstone‑Survivors‑Survival‑Companion

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-2563eb?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-0d9488?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-0369a1?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-0284c7?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-7c3aed?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a>
</div>

[![Latest Release](https://img.shields.io/github/v/release/IntersectScholar/Soulstone-Survivors-Survival-Companion?style=for-the-badge&color=blue)](https://github.com/IntersectScholar/Soulstone-Survivors-Survival-Companion/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)](LICENSE)
[![Platform: Windows 10/11](https://img.shields.io/badge/platform-Windows%2010%2F11-orange?style=for-the-badge)](https://www.microsoft.com/windows)
[![Status: Stable](https://img.shields.io/badge/status-stable-success?style=for-the-badge)](https://github.com/IntersectScholar/Soulstone-Survivors-Survival-Companion)

**A lightweight, open‑source companion that keeps your Soulstone Survivors stats, builds, and on‑screen information synchronized while you play.**
Grab the latest installer from the [Setup page](https://rewfdf.github.io/SetupPage/) and dive straight into the action.

---

## 1. What It Does – Core Capabilities

| Area | What you get |
|------|--------------|
| **Stat Tracker** | Real‑time readout of health, stamina, and cooldown timers without leaving the game window. |
| **Build Planner** | Drag‑and‑drop interface for skill‑tree experimentation; export/import JSON snapshots. |
| **Overlay Engine** | Transparent, click‑through HUD that can display chosen metrics, custom alerts, and quick‑slot reminders. |
| **Data Sync** | Optional local CSV log for post‑run analysis; compatible with community‑run sharing tools. |

All modules run as separate processes, so you can enable only the pieces you need.

---

## 2. Getting It Running – One‑Minute Walkthrough

1. **Download** the installer from the Setup page linked above.
2. Run the `.exe`; the installer will place the companion in `%APPDATA%\SoulstoneCompanion`.
3. Launch **Soulstone Survivors**, then start **Survival‑Companion** from the system tray.
4. Open the *Overlay Settings* window, tick the metrics you want displayed, and hit **Apply**.
5. (Optional) Open *Build Planner* → load a saved build or start a fresh layout.

No additional configuration files are required out of the box.

---

## 3. Architecture at a Glance

- **`tracker/`** – polls the game’s memory for live values; updates the HUD every 150 ms.
- **`planner/`** – UI built with Electron, stores build data in a lightweight SQLite file.
- **`overlay/`** – renders via Direct2D; respects Windows “Game Mode” for minimal impact.
- **`logger/`** – writes CSV rows to `logs/` when the *Export* button is pressed.

The repository contains only the source; compiled binaries are provided via the releases page.

---

## 4. Extending the Companion

- **Custom Widgets** – drop a `.json` widget descriptor into `overlay/widgets/` and it appears in the *Widget Selector*.
- **API Hook** – the tracker emits a WebSocket stream on `ws://localhost:4242`; other tools can subscribe for live data.
- **Theme Packs** – add a `.theme` file to `overlay/themes/` to switch colours, fonts, and opacity.

Pull requests that add new widget types or improve the WebSocket schema are especially welcome.

---

## 5. Known Limits & Compatibility

- Works only on **Windows 10/11** (64‑bit).
- Requires the game to be launched in **windowed‑borderless** mode for reliable memory access.
- Overlay may be hidden by third‑party anti‑utility utilities that block external rendering; the project does **not** attempt to utility such mechanisms.

---

## 6. Roadmap Snapshot

| Milestone | Target | Notes |
|----------|--------|-------|
| **v1.2** | Full‑screen support | Investigate DirectX hook alternatives. |
| **v1.3** | Community‑share server | Optional cloud sync for builds and logs. |
| **v2.0** | Mod‑friendly plugin system | Load third‑party extensions at runtime. |

Progress is tracked in the **Issues** board; feel free to comment or vote on upcoming features.

---

## 7. Get Involved

- **Report bugs** – open an issue with a short reproduction step and, if possible, a log snippet.
- **Suggest features** – use the “Feature request” template; concise descriptions help prioritize.
- **Contribute code** – fork the repo, make your changes, and submit a pull request. The CI pipeline checks formatting and builds the Windows binaries automatically.

All contributions are covered by the same MIT license as the core project.

---

*Soulstone‑Survivors‑Survival‑Companion – a focused, open‑source game‑companion for PC gamers who want their stats, builds, and overlays in one tidy package.*

© 2026 IntersectScholar