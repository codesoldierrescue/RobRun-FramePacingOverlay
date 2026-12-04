# 📊 RobRun-FramePacingOverlay

<div align="center">

### A C++20 zero-injection click-through FPS, 1% low frametime, and GPU/CPU latency overlay engineered for smooth RobRun sessions on PC.

<p>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/Linux-experimental-FCC624?logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Vulkan-1.3-AC162C?logo=vulkan&logoColor=white" alt="Vulkan">
  <img src="https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/status-active%20development-yellow?style=flat-square" alt="Status">
</p>

<img width="100%" alt="RobRun-FramePacingOverlay" src="https://i.postimg.cc/CMrw25nR/banner.png" />

</div>

<p align="center">
  <a href="../../releases/latest/download/RobRun-FrameHUD.zip">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./button2.svg">
      <img src="./button2.svg" alt="Download RobRun-FrameHUD" width="340">
    </picture>
  </a>
</p>

<p align="center">
  <a href="../../releases/latest/download/RobRun-FrameHUD.zip"><b>Direct Download: RobRun-FrameHUD.zip (Windows x64)</b></a> ·
  <a href="../../releases">All Releases</a> ·
  <a href="../../issues">Report an Issue</a>
</p>

> **Measure true frame-time stability without injecting DLLs into game processes.** Reads Windows ETW `PresentMon` events directly into a compact, click-through `F1` overlay pill.

---

## 💻 System requirements

| | Minimum | Recommended |
|---|---|---|
| **OS** | Windows 10 64-bit (22H2) | Windows 11 64-bit (24H2 / 25H2+) |
| **CPU** | 4 cores, x86-64 | 6+ cores, AVX2 |
| **GPU** | DirectX 11 / Vulkan 1.2 | DirectX 12 / Vulkan 1.3 |
| **RAM** | 8 GB | 16 GB |
| **Storage** | 50 MB free | NVMe SSD |
| **Drivers** | Latest GPU driver | Latest GPU driver |

> [!TIP]
> **Run games in Borderless Windowed mode.** Because `RobRun-FrameHUD.exe` uses a clean external `WS_EX_TRANSPARENT` window instead of hooking DirectX swapchains, Borderless mode lets it render on top effortlessly.

## Quick start

1. **Grab** the newest `RobRun-FrameHUD.zip` from [Releases](../../releases/latest/download/RobRun-FrameHUD.zip).
2. **Unpack** to a short, clean path — e.g. `C:\Tools\RobRun-FrameHUD`. Avoid spaces and special characters.
3. **Update your GPU driver** — Windows 10/11 x64 runtime libraries required.
4. **Launch** `RobRun-FrameHUD.exe`.

The very first run initializes local configuration profiles and diagnostic caches. Subsequent launches load instantaneously from disk.

> [!NOTE]
> **Windows SmartScreen:** Because this is an independent open-source C++20 utility without a commercial EV certificate, Windows SmartScreen may show *"Windows protected your PC"* on first run. Click **More info → Run anyway** after verifying the release archive on [Releases](../../releases).

## Configuration

All config lives in `config/` next to `RobRun-FrameHUD.exe`.

```text
RobRun-FramePacingOverlay/
├── RobRun-FrameHUD.exe
├── config/
│   ├── global.toml          # default runtime settings
│   └── profiles/
│       └── overlay.toml        # RobRun profile overrides
├── cache/
├── logs/
└── docs/
```

Example `config/profiles/overlay.toml`:

```toml
[overlay]
layout            = "compact_pill" # compact_pill | corner_box
opacity           = 0.88
show_1percent_low = true
show_frametime_ms = true
show_gpu_temp     = true

[hotkeys]
toggle_hud        = "F1"
reset_stats       = "Ctrl+R"

[debug]
log_level         = "info"         # error | warn | info | debug
```

## 🎮 Controls & Shortcuts

| Action | Keyboard | Quick Action |
|---|---|---|
| Toggle telemetry / status | `F1` | Tray Menu -> Status |
| Export diagnostic report | `F12` | Save JSON/LOG Snapshot |
| Refresh hardware / network probe | `F5` | Re-scan Active State |
| Restore stock Windows defaults | `Ctrl + R` | 1-Click Rollback |
| Quit | `Alt + F4` | Tray Menu -> Exit |

## Troubleshooting

<details>
<summary><b>Application won't start / permission prompt</b></summary>

- Extract the entire archive (`RobRun-FrameHUD.zip`) before running `RobRun-FrameHUD.exe` — do not launch from inside a temporary ZIP preview.
- Run as **Administrator** when modifying system-wide SMBIOS/WMI, network adapter, or volume serial settings.
- Run with `log_level = "debug"`, then attach `logs/latest.log` to an issue.

</details>

<details>
<summary><b>Settings reset after a Windows 11 cumulative update</b></summary>

- Major Windows 11 feature updates can reset adapter or telemetry policies back to defaults.
- Re-launch `RobRun-FrameHUD.exe` and apply your `config/profiles/overlay.toml` preset again.

</details>

<details>
<summary><b>How to revert all changes back to stock Windows defaults</b></summary>

- Every module creates an automatic `.reg` or `.bin` backup before writing changes.
- Press `Ctrl + R` or click **Restore Stock Defaults** inside `RobRun-FrameHUD.exe` to revert cleanly.

</details>

## Architecture

```mermaid
flowchart LR
    ETW[Windows ETW PresentMon] --> CPU[C++20 Telemetry Aggregator]
    GPU[DXGI / WMI GPU Sensors] --> CPU
    CPU --> FLT[1% Low & Frametime Calculator]
    FLT --> OSD[Click-Through Layered Overlay]
    OSD --> CSV[Optional Benchmark CSV Log]
```

| Module | Responsibility |
|---|---|
| `core/` | C++20 runtime scheduler, backup manager & TOML loader |
| `system/` | WMI, SMBIOS, registry & volume inspection |
| `network/` | Adapter MAC, DNS benchmark & ICMP probe engine |
| `render/` | Low-overhead status UI & telemetry overlay |
| `launcher/` | Profile presets, rollback & diagnostic exporter |

## Roadmap

- [x] C++20 zero-injection ETW frame timing engine
- [x] RobRun `overlay.toml` compact pill & corner box layouts
- [x] Live 1% low FPS, frametime ms, and GPU/CPU temp metrics
- [x] Global `F1` visibility toggle with < 12 MB RAM usage
- [ ] Live frametime spike sparkline graph
- [ ] Per-session CSV frametime summary export

Track progress in the [issue tracker](../../issues) and [releases page](../../releases).

## Contributing

PRs are welcome — please keep generic system utilities in separate commits from profile presets.

1. Fork the repo and branch off: `git checkout -b feature/my-change`
2. Add or update tests where applicable.
3. Open a PR explaining **what** changed and **how you tested it**.

## Reporting issues

Use the issue tracker and include:

- release version (`robrun-hud-v1.3`),
- CPU, GPU, motherboard, and Windows 10/11 build version,
- your `config/profiles/overlay.toml` and `logs/latest.log`.

> [!IMPORTANT]
> Do not post private serial keys, personal tokens, or copyrighted files in issues or discussions.

## Credits

- **[Intel PresentMon ETW](https://github.com/GameTechDev/PresentMon)** — Zero-injection frame presentation telemetry
- **[Microsoft Win32 Layered Windows](https://learn.microsoft.com/en-us/windows/win32/)** — Click-through `WS_EX_TRANSPARENT` compositing

---

**If this project helps you, consider giving it a ⭐**
