<div align="center">
  <img src="assets/app-icon.png" alt="NetFlow App Icon" width="110" height="110" />
  <h1>NetFlow for iOS</h1>
  <p><strong>Live Network Speed Monitor, Floating PiP Pill, Dynamic Island & On-Device Data Usage Tracker</strong></p>
  <p>
    <a href="https://github.com/Parbindersran/NetFlow-Releases/releases/latest">
      <img src="https://img.shields.io/badge/Latest-v0.5.3-0EA5E9?style=for-the-badge" alt="Latest Release v0.5.3" />
    </a>
    <img src="https://img.shields.io/badge/iOS-17.0%2B-111827?style=for-the-badge&logo=apple&logoColor=white" alt="iOS 17.0+" />
    <img src="https://img.shields.io/badge/Privacy-100%25%20On--Device-10B981?style=for-the-badge" alt="100% On-Device" />
  </p>
  <p>
    <a href="https://parbindersran.github.io/NetFlow-Releases/"><strong>🌐 Open Web Release Portal</strong></a> ·
    <a href="https://github.com/Parbindersran/NetFlow-Releases/releases/download/v0.5.3/NetFlow-v0.5.3.ipa"><strong>⬇️ Download NetFlow-v0.5.3.ipa</strong></a> ·
    <a href="https://github.com/Parbindersran/NetFlow-Releases/releases"><strong>📦 All Releases</strong></a>
  </p>
</div>

---

## Quick Install (iPhone / iPad)

### Option 1 — AltStore / SideStore (Recommended for Auto-Updates)
Copy and add this source URL inside **AltStore** or **SideStore** (`Sources → +`):

```text
https://raw.githubusercontent.com/Parbindersran/NetFlow-Releases/main/apps.json
```

Or open the [**NetFlow Web Portal**](https://parbindersran.github.io/NetFlow-Releases/) on your iPhone Safari browser for one-tap **Add to AltStore / SideStore** buttons.

### Option 2 — Direct `.ipa` Sideload (Sideloadly / LiveContainer / TrollStore)
1. Download [**NetFlow-v0.5.3.ipa**](https://github.com/Parbindersran/NetFlow-Releases/releases/download/v0.5.3/NetFlow-v0.5.3.ipa) from the [v0.5.3 Release](https://github.com/Parbindersran/NetFlow-Releases/releases/tag/v0.5.3).
2. Sign and install using **Sideloadly**, **AltStore**, **SideStore**, **LiveContainer**, or **TrollStore**.
3. **Updating from an older version?** Sign with the **same Apple ID** and keep the default bundle ID (`com.parbindersran.NetFlow`) so your sessions, daily usage history, and settings stay intact.

---

## Latest Release — `v0.5.3` (2026-12-11)

| Item | Value |
| --- | --- |
| **Version** | `0.5.3` |
| **Minimum iOS** | iOS `17.0`+ (with Liquid Glass enhancements on iOS 26+) |
| **Package** | `NetFlow-v0.5.3.ipa` (`1,352,745` bytes / `1.29 MiB`) |
| **SHA-256** | `36705604ad50b0732bb2b55392643c6b110ec897f6be855799a1e84fc369555a` |
| **Developer** | **Parbinder Singh Sran** ([@Parbindersran](https://github.com/Parbindersran)) |

### What's New in `v0.5.3`
- **Dynamic Island & Lock Screen Updates:** Fixed Live Activity state/unit sync across processes, background transition task burst, and added a 1-tap `↻ Refresh` (`LiveActivityIntent`) button directly on Lock Screen & Expanded Island.
- **Tight-Fit Floating PiP Pill + Styles:** PiP video buffer now measures text & icons dynamically with full-bleed background themes (`Pitch Black`, `Slate Glass`, `Match Theme`, `Light Pill`), optional live Ping (`ms`), and `+` / `−` size controls (`8–34 pt`).
- **Continuous Ping, Awake HUD & Smart Goals:** Lightweight 4s TCP Ping/Jitter/Loss monitor, `Keep Screen Awake` on StandBy HUD / Home, and activity readiness badges (`Ready for 4K`, `Low-Ping Ready`, `HD Call Ready`).
- **Inputs, 10 Languages & Organized Settings:** `+` / `−` controls for Speed Size and Line Thickness, editable GB inputs (`0 = Unlimited`) + Carrier Bill Offset calibration, 10 languages (including Hindi, Spanish, French, German, Portuguese, Arabic RTL, Chinese, Japanese), searchable Settings, Chart/Table switch in Usage, Tag filters & single delete in Sessions, and PNG Usage Summary cards.
- **Stability & Alerts:** Connection Stability Score (`0–100`) with 7-day drops/switches/uptime streak, configurable Daily Summary notification schedule, and Lock Screen Sparkline widget deep links.

---

## Key Features

- **Always-On Live Speed Monitor:** Live device-wide download and upload throughput, independent of Dynamic Island availability.
- **Floating Picture-in-Picture (PiP) Pill:** Keep live download/upload speeds floating over any app, with **Minimal PiP** (numbers only), selectable **Download / Upload / Both**, optional `↓ ↑` arrows, and adjustable text size.
- **Dynamic Island & Lock Screen Live Activity:** Compact, minimal, expanded, and Lock Screen live speed cards with interactive controls.
- **Live Speed Stopwatch:** Time runs with **Laps**, average speed, peak tracking, active/idle breakdown, and data consumed.
- **7 Speed Graph Styles & 5 Usage Views:** Smooth line, Bar, Area, Step, Sparkline, Gauge, and Dual Overlay — plus a clean **Table Only** view for usage history and CSV export.
- **Data Usage & Alerts:** Daily/weekly/monthly Wi-Fi and Cellular tracking with 32-bit wrap & reboot safety, billing cycle progress bar, daily limit alerts, and heavy Wi-Fi alerts.
- **Tools & Network Inspector:** Connection watchdog, TLS probe, DNS benchmark, public/carrier/Wi-Fi details, and secondary `URLSession` Speed Test.
- **Personalization & Backup:** 6 adaptive app icons (DualWave, IslandPill, MinimalMono, SignalOrbit, SpeedGauge, Classic), customizable bottom tabs & default launch tab, English & Punjabi localization, and JSON Backup & Restore.

---

## Privacy & Honest iOS Limits

- **100% On-Device:** Zero accounts, zero analytics SDKs, zero tracking, and zero external servers. All usage counters, session logs, and backups stay on your iPhone.
- **iOS Counter Reality:** iOS does not allow continuous background polling or expose per-app traffic / cellular dBm. NetFlow computes usage from kernel interface byte-counter deltas across foreground use, widgets, notifications, and system-scheduled background refreshes (`BGTaskScheduler`). Very long sleeps or device reboots between launches can miss unrecorded deltas.

---

<div align="center">
  Built by <a href="https://github.com/Parbindersran"><strong>Parbinder Singh Sran</strong></a> ·
  <a href="https://github.com/Parbindersran?tab=repositories">More on @Parbindersran</a>
</div>
