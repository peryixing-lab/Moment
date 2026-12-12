<h1 align="center">Moment (此刻)</h1>

<p align="center">
  <strong>HarmonyOS Context-Aware Info & Interactive Dynamic Widget App · Smart Ranking for Timetable / Tasks / Pomodoro</strong>
</p>

<p align="center">
  <a href="./README.md">简体中文</a> · <strong>English</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HarmonyOS-API%2026%20%C2%B7%20Stage-111111?style=flat-square" alt="HarmonyOS API 26 Stage" />
  <img src="https://img.shields.io/badge/ArkTS-ArkUI%20%C2%B7%20Dynamic%20Form-2563EB?style=flat-square" alt="ArkTS ArkUI Dynamic Form" />
  <img src="https://img.shields.io/badge/Form%20Factor-Phone%20%C2%B7%202in1%20Freeform-0EA5E9?style=flat-square" alt="Phone and 2in1" />
  <img src="https://img.shields.io/badge/Privacy-Local--First-059669?style=flat-square" alt="Local-First" />
</p>

<p align="center">
  <a href="#quick-start-and-permissions"><strong>Quick Start</strong></a> ·
  <a href="#widget-previews">Widget Previews</a> ·
  <a href="#what-can-this-app-do">Core Features</a> ·
  <a href="#multi-device-adaptation-and-architecture">Architecture</a> ·
  <a href="#project-structure">Project Structure</a>
</p>

---

> Information shouldn't require hunting—it should surface right when you need it. Bring scattered schedules, to-do lists, and Pomodoro timers straight to your home screen, automatically prioritized by your current time, location, and Wi-Fi.

Moving between lecture halls, libraries, meeting rooms, and daily commutes usually repeats the same tedious routine:

- Opening your timetable to check the next room, flipping to your to-do list to see what's due soon, and switching to a timer to start focusing—splitting one decision across three or four separate apps;
- Different contexts demand completely different details (class needs room and period, the library needs tasks and a Pomodoro timer, commuting only needs the next-hour preview), yet traditional lists never re-rank around your surroundings;
- Most home-screen widgets are static views—checking off a task or starting focus still forces the full main app to launch;
- When managing personal schedules, locations, and Wi-Fi rules, you want everything stored locally on-device rather than uploaded to third-party servers.

**`Moment`** is a context-aware information and desktop widget app built with **HarmonyOS (API 26 · Stage Model · ArkTS / ArkUI)**: it automatically determines your active context from manual selection, location / Wi-Fi, current classes, and time rules, delivers instant interactions through `2×2` / `2×4` / `4×4` Dynamic Form widgets, and adapts cleanly across phones and 2in1 freeform windows.

---

## Widget Previews

| 2×2 | 2×4 | 4×4 |
| :---: | :---: | :---: |
| ![2×2 Home-Screen Widget](exports/widgets/moment-scene-widget-2x2.png) | ![2×4 Home-Screen Widget](exports/widgets/moment-scene-widget-2x4.png) | ![4×4 Home-Screen Widget](exports/widgets/moment-scene-widget-4x4.png) |

---

## What Can This App Do?

- **Multi-Signal Scene Recommendation Engine**: Built-in preset scenes including Library, Class, Meeting, and Commute, resolved strictly in priority order: "Manual Selection → Location / Wi-Fi → Class → Time Rules → Default Scene".
- **Context-Aware Priority Ranking**: Weighs current class status, task deadlines, task priority, and focus timer progress to elevate the single most actionable item to your home focus card.
- **Multi-Source Timetable Management**: Supports manual course CRUD plus direct selection and import from the system calendar or parsing VCS / ICS schedule files.
- **Scene-Scoped Tasks & Pomodoro Focus**: Configure tasks with priorities and deadlines per scene, paired with `25`-min, `45`-min, or custom focus durations that can start or end at any moment.
- **Automated Scene Switching Rules**: Trigger scene switches automatically by day of week, time window, geolocation, or connected Wi-Fi network, or pin a manual scene temporarily or indefinitely.
- **Three Interactive Widget Sizes**: Offers `2×2`, `2×4`, and `4×4` Dynamic Form widgets for checking off tasks, toggling focus timers, restoring auto-scene detection, and switching scenes right from the home screen.
- **Completely Local-First**: All courses, tasks, rules, focus sessions, and preferences are stored on-device with no remote account required.

---

## Multi-Device Adaptation and Architecture

### Tech Stack

- **App Model & Language**: HarmonyOS Stage Model, ArkTS / ArkUI, HarmonyOS SDK API 26
- **Widgets & Persistence**: Dynamic Form home-screen widgets, ArkData Preferences local storage
- **Testing**: Hypium / Hamock unit tests

### Responsive Breakpoints & 2in1 (PC) Freeform Windows

- **One-Codebase Multi-Device Grid**: Follows `sm (< 600vp)` / `md (600–840vp)` / `lg (≥ 840vp)` breakpoints using `GridRow / GridCol`—the home view switches to a two-column layout (scene hero card left + today's focus right) at `lg`; course / task / rule lists use a two-column card grid on wide screens (container capped at `1040vp`); form and settings pages remain centered in a narrow reading column.
- **2in1 Freeform Window Experience**: Declares the `2in1` device type per Huawei's PC window adaptation guidelines, sets a `720×1080vp` centered initial launch window via `ohos.ability.window.*` metadata (avoiding programmatic `resize` jumps), enables `setWindowRectAutoSave(true)` for window geometry memory, enforces a `360×240vp` minimum window size supporting half-screen split and maximize, and preserves the system titlebar controls.

---

## Quick Start and Permissions

### 1. Environment & Running

- **Requirements**: DevEco Studio (with HarmonyOS SDK API 26) + a HarmonyOS physical device, emulator, or Previewer.
- **Build & Run**:

```bash
git clone https://github.com/peryixing-lab/Moment.git
```

1. Open the repository root in DevEco Studio and wait for `oh-package.json5` dependency installation and project sync to finish;
2. Configure your personal debug signing inside DevEco Studio (certificates, private keys, and local paths are excluded from the repository);
3. Select the `entry` module and target device, then click Run.

### 2. On-Demand Permissions

Location, Wi-Fi, and calendar permissions are requested only when enabling the corresponding scene rules or import features; local courses, tasks, rules, and focus records are never committed to the repository:

| Permission | Purpose & Trigger |
| :--- | :--- |
| **Calendar Read** | Select and import personal class timetables from the system calendar |
| **Approximate / Precise Location** | Determine whether the device has entered a user-configured location rule radius |
| **Wi-Fi & Network Info** | Match user-configured Wi-Fi SSID scene rules |
| **Internet Access** | Satisfies HarmonyOS network capability declaration requirements |

<details>
<summary>Expand: Test Records, Visual QA & Security Guidelines</summary>

- **Unit Tests**: Located under `entry/src/test/` (powered by Hypium / Hamock).
- **Widget Visual Verification**: Covers minimum, default, and maximum Previewer dimensions across `2×2`, `2×4`, and `4×4` widget sizes; visual and interaction QA screenshots are stored in `qa/` and [`design-qa.md`](design-qa.md).
- **Signing & Security**: `.gitignore` excludes local configs, build outputs, IDE caches, signing certificates, private keys, and environment files; manage signing materials independently in DevEco Studio and never commit passphrases or certificates to version control.

</details>

---

## Project Structure

```text
Moment/
├── AppScope/                         # App-level config & global resources
├── entry/
│   └── src/main/
│       ├── ets/
│       │   ├── common/               # Colors, typography, dimensions & common utilities
│       │   ├── components/           # Reusable ArkUI components
│       │   ├── database/             # Local database versioning & migration logic
│       │   ├── form/                 # Home-screen widgets (Form) & data adapters
│       │   ├── model/                # Course, task & scene data models
│       │   ├── pages/                # Home and management pages
│       │   ├── repository/           # Local data access layer
│       │   └── service/              # Scene decision engine, ranking & business services
│       ├── resources/                # Strings, colors & widget configs
│       └── test/                     # Unit test cases
├── exports/widgets/                  # Widget showcase images (2×2 / 2×4 / 4×4)
├── qa/                               # Visual acceptance screenshots
└── design-qa.md                      # Home widget visual & interactive QA log
```
