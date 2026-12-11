<div align="center">
  <img src="assets/app-icon.png" alt="NetFlow App Icon" width="110" height="110" />
  <h1>NetFlow — iOS &amp; Android</h1>
  <p><strong>Live Network Speed Monitor, Floating Overlay Pill, Status Bar &amp; Dynamic Island, &amp; On-Device Data Usage Tracker</strong></p>
  <p>
    <a href="https://github.com/Parbindersran/NetFlow-Releases/releases/tag/v0.5.4-android">
      <img src="https://img.shields.io/badge/Android-v0.5.4%20(.apk)-10B981?style=for-the-badge&logo=android&logoColor=white" alt="Android v0.5.4" />
    </a>
    <a href="https://github.com/Parbindersran/NetFlow-Releases/releases/tag/v0.5.3">
      <img src="https://img.shields.io/badge/iOS-v0.5.3%20(.ipa)-0EA5E9?style=for-the-badge&logo=apple&logoColor=white" alt="iOS v0.5.3" />
    </a>
    <img src="https://img.shields.io/badge/Privacy-100%25%20On--Device-6366F1?style=for-the-badge" alt="100% On-Device" />
  </p>
  <p>
    <a href="https://parbindersran.github.io/NetFlow-Releases/"><strong>🌐 Open Web Release Portal</strong></a> ·
    <a href="https://github.com/Parbindersran/NetFlow-Releases/releases/download/v0.5.4-android/NetFlow-Android-v0.5.4.apk"><strong>🤖 Download Android APK (v0.5.4)</strong></a> ·
    <a href="https://github.com/Parbindersran/NetFlow-Releases/releases/download/v0.5.3/NetFlow-v0.5.3.ipa"><strong>🍎 Download iOS IPA (v0.5.3)</strong></a>
  </p>
</div>

---

## Android Download & Install (`v0.5.4`)

1. Download [**NetFlow-Android-v0.5.4.apk**](https://github.com/Parbindersran/NetFlow-Releases/releases/download/v0.5.4-android/NetFlow-Android-v0.5.4.apk) from the [Android v0.5.4 Release](https://github.com/Parbindersran/NetFlow-Releases/releases/tag/v0.5.4-android).
2. Open the `.apk` on your Android phone (`Android 8.0+`, API 26–35) and allow installing unknown apps if prompted.
3. Inside NetFlow, grant **Notifications** (for the 24/7 status-bar live speed monitor) and optionally **Display over other apps** (`SYSTEM_ALERT_WINDOW`) to enable the draggable battery-icon-sized floating pill (`6–28 sp`).

| Item | Value |
| --- | --- |
| **Version** | `0.5.4` |
| **Minimum Android** | Android `8.0`+ (API `26`, target SDK `35`) |
| **Package** | `NetFlow-Android-v0.5.4.apk` (`1,355,564` bytes / `1.29 MiB`) |
| **Package ID** | `com.parbindersran.netflow` |
| **SHA-256** | `b8601650ca60f7d2c36ffd94a25ceeae301794bdfe3cb3bdcbdbce9ee0e7131d` |
| **Developer** | **Parbinder Singh Sran** ([@Parbindersran](https://github.com/Parbindersran)) |

### Highlights in Android `v0.5.4`
- **24/7 Status-Bar Speed Monitor:** Persistent foreground notification showing live Download, Upload, Ping, and today's Wi-Fi/Mobile usage even when minimized or locked.
- **Draggable Floating Pill Overlay (`6–28 sp`):** Resize down to status-bar battery-icon size (`+` / `−`), Full or Minimal mode, 4 pill themes (`Pitch Black`, `Slate Glass`, `Match Theme`, `Light Pill`), floating over every app.
- **Live Speed + Stopwatch + StandBy HUD:** Dual-overlay and 7 graph styles, configurable `+` / `−` speed size & line thickness, Laps & average breakdown, and `Awake ON` StandBy HUD.
- **Usage Analytics & Alerts:** `TrafficStats` delta tracking + rollover safety, editable `0 GB` = Unlimited limits, Carrier Bill Offset calibration, Chart & Table-Only views, CSV/PNG export, Home Screen Widget, Stability Score (`0–100`), Daily Summary notification, and JSON Backup & Restore.
- **10 Languages & Searchable Settings:** English, Punjabi, Hindi, Spanish, French, German, Portuguese, Arabic (RTL), Chinese, and Japanese.

---

## iOS Download & Install (`v0.5.3`)

### Option 1 — AltStore / SideStore (Recommended for Auto-Updates)
Copy and add this source URL inside **AltStore** or **SideStore** (`Sources → +`):

```text
https://raw.githubusercontent.com/Parbindersran/NetFlow-Releases/main/apps.json
```

Or open the [**NetFlow Web Portal**](https://parbindersran.github.io/NetFlow-Releases/) on your iPhone Safari browser for one-tap **Add to AltStore / SideStore** buttons.

### Option 2 — Direct `.ipa` Sideload (Sideloadly / LiveContainer / TrollStore)
1. Download [**NetFlow-v0.5.3.ipa**](https://github.com/Parbindersran/NetFlow-Releases/releases/download/v0.5.3/NetFlow-v0.5.3.ipa) from the [iOS v0.5.3 Release](https://github.com/Parbindersran/NetFlow-Releases/releases/tag/v0.5.3).
2. Sign and install using **Sideloadly**, **AltStore**, **SideStore**, **LiveContainer**, or **TrollStore**.
3. Keep the **same Apple ID** and bundle ID (`com.parbindersran.NetFlow`) when updating so your sessions and history stay intact.

| Item | Value |
| --- | --- |
| **Version** | `0.5.3` |
| **Minimum iOS** | iOS `17.0`+ (with Liquid Glass enhancements on iOS 26+) |
| **Package** | `NetFlow-v0.5.3.ipa` (`1,352,745` bytes / `1.29 MiB`) |
| **SHA-256** | `36705604ad50b0732bb2b55392643c6b110ec897f6be855799a1e84fc369555a` |

---

## Privacy & Platform Notes

- **100% On-Device:** Zero accounts, zero analytics SDKs, zero tracking, and zero external servers. All usage counters, session logs, and backups stay on your device.
- **Honest Platform Limits:** Android's foreground service provides continuous 24/7 speed monitoring and system-wide pill overlays; iOS restricts background polling and uses interface byte-counter deltas + Dynamic Island / tight-fit Picture-in-Picture overlays.

---

<div align="center">
  Built by <a href="https://github.com/Parbindersran"><strong>Parbinder Singh Sran</strong></a> ·
  <a href="https://github.com/Parbindersran?tab=repositories">More on @Parbindersran</a>
</div>
