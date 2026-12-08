# Voicemeeter Auto Output Select

[![Windhawk Mod](https://img.shields.io/badge/Windhawk-Mod-0078D7?style=flat-square&logo=windows&logoColor=white)](https://windhawk.net/mods/voicemeeter-auto-output-select)
[![Language](https://img.shields.io/badge/Language-C%2B%2B20-blue.svg?style=flat-square)](https://en.wikipedia.org/wiki/C%2B%2B20)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(x86%20%2F%20x64%20%2F%20ARM64)-brightgreen.svg?style=flat-square)]()
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)

> **Automatically detects when disconnected Voicemeeter hardware output devices (`A1`-`A5`) come back online and reconnects them to their original output slots without restarting the Voicemeeter audio engine.**

![Before and after automatic reconnection in Voicemeeter](preview.webp)

---

## The Problem This Solves

When a physical playback device assigned to a Voicemeeter hardware output (`A1`, `A2`, `A3`, `A4`, or `A5`) disconnects briefly or accidentally (3.5mm jack bump, USB DAC unplug, Bluetooth headset power-off/range drop), Voicemeeter marks that bus in red and stops sending audio to it even after Windows reconnects the device seconds later.

To restore audio manually, you normally have to:
1. Click the disconnected bus (`A1`-`A5`) to open the device menu (often closing and reopening it until Windows finishes enumerating the device).
2. Click the returned device, answer **Yes** to `"This device is already selected. Do You want to Remove this selection ?"`.
3. Click the bus again and re-select the device a second time.

The alternative built into Voicemeeter (**Auto Restart Audio Engine**) restarts the **entire** audio engine whenever a device changes, dropping all other active outputs, inputs, virtual buses, and VBAN streams.

**Voicemeeter Auto Output Select** automates only the targeted per-bus clear-and-reselect workflow so only the affected output slot reconnects while every other bus keeps playing uninterrupted.

---

## Key Features

- **No Audio Engine Restarts:** Never triggers `Command.Restart`. Clears and re-assigns only the specific hardware output bus (`Bus[i].device.<driver>`) whose device returned.
- **Event-Driven, Zero Idle CPU:** Listens to Windows Core Audio `IMMNotificationClient` callbacks and `WM_DEVICECHANGE` (`KSCATEGORY_AUDIO`) hardware notifications, remaining idle with zero polling overhead when devices are stable.
- **All Voicemeeter Editions:** Automatically detects Voicemeeter Standard (`A1`), Banana (`A1`-`A3`), and Potato (`A1`-`A5`), including 32-bit, 64-bit, and Chroma (`*_vmchroma.exe`) builds.
- **All Driver Types Supported:** Handles `WDM (WASAPI)`, `KS`, `MME`, and `ASIO` bus selections via the official Voicemeeter Remote API (`VoicemeeterRemote`).
- **WDM Dead-Session Recovery:** Inspects WASAPI render sessions via `IAudioSessionManager2` so WDM outputs that are active in Windows yet stuck dead/red in Voicemeeter when Windhawk starts (or after a micro-drop) are automatically healed.
- **Respects Manual Changes:** Aborts recovery immediately if you manually clear or switch a bus to another device during the settle delay.

---

## Architecture

```
+-------------------------------------------------------------------------+
| Windows Audio & Device Events                                           |
| - IMMNotificationClient (OnDeviceStateChanged / Added / Removed)        |
| - WM_DEVICECHANGE (KSCATEGORY_AUDIO arrival / removal)                  |
+------------------------------------+------------------------------------+
                                     | Wake worker event
                                     v
+-------------------------------------------------------------------------+
| Dedicated Tool Process (windhawk.exe -tool-mod)                         |
| 1. Query Bus[0..N-1].device.name & .type via VoicemeeterRemote          |
| 2. Cross-check VBVMR_Output_GetDeviceDescW & active CoreAudio endpoints |
| 3. For WDM: verify active Voicemeeter WASAPI session (IAudioSessionMgr) |
+------------------------------------+------------------------------------+
                                     | Device returned & settled
                                     v
+-------------------------------------------------------------------------+
| Single-Bus Recovery (Zero Engine Restart)                               |
| 1. Clear only affected bus:  Bus[i].device.<driver> = ""                |
| 2. Wait clearStepDelayMs (confirm slot cleared)                         |
| 3. Re-assign original device: Bus[i].device.<driver> = "<deviceName>"   |
+-------------------------------------------------------------------------+
```

---

## Installation

1. Install [Windhawk](https://windhawk.net/).
2. Search for **Voicemeeter Auto Output Select** in Windhawk Mods and click **Install**.
3. *(Or install from source)* Enable **Developer mode** in Windhawk, create a new mod with ID `voicemeeter-auto-output-select`, paste [`voicemeeter-auto-output-select.wh.cpp`](./voicemeeter-auto-output-select.wh.cpp), and click **Compile mod**.

---

## Settings Reference

| Setting | Default | Description |
| :--- | :--- | :--- |
| **Monitor Bus A1..A5** | `true` | Enable or disable automatic reconnection per hardware output bus (`A4`/`A5` apply to Voicemeeter Potato). |
| **Reconnect Settle Delay (ms)** | `1000` | Delay (`100`-`30000` ms) after Windows detects the returned device before Voicemeeter re-selects it (gives Bluetooth and USB DAC drivers time to settle). |
| **Clear-to-Reselect Delay (ms)** | `150` | Delay (`50`-`5000` ms) between clearing the stale bus entry (`""`) and re-assigning the device name. |
| **Recover Dead WDM Outputs on Startup** | `true` | Detect and reconnect WDM outputs that are active in Windows yet stuck disconnected in Voicemeeter on mod startup/reload. |
| **Excluded Devices (Optional)** | `[""]` | Case-insensitive device name or keyword list to ignore during automatic reconnection. |

---

## Feedback & Issues

Report bugs or suggest improvements at [GitHub Issues](https://github.com/Dev-StudioCode/Voicemeeter-Auto-Output-Select/issues).

---

## License

Distributed under the [MIT License](LICENSE). Copyright (c) 2026 [Dev-StudioCode](https://github.com/Dev-StudioCode).
