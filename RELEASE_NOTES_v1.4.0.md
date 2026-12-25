# mister dika — Huawei BOLT E5372s Companion v1.4.0 (Teacher & Informatics Edition)

Standalone Windows 10/11 (x64) Plug-and-Play Companion Application, on-device ARMv5TEJ Linux TFT display daemon, and SIM-less USB Wi-Fi Adapter toolkit for the **Huawei BOLT E5372Ts-620**.

## Highlights
- **Real-Time 128×128 Full-Color TFT PC Display** (up to 34–46 FPS over USB `192.168.1.1:5372` and Same Wi-Fi Wireless Mode with UDP `5373` LAN auto-discovery).
- **11 Display Modes & 5 RGB565 Themes:** PC System Monitor (CPU/GPU/AMD ADL2 Temp/RAM/Net), Dual-Page Network & Server Diagnostics (Ping, DNS, Gateway, Cloudflare Tunnel, HTTP Endpoints), Teacher Dashboard (dynamic schedule + optional DPAPI-encrypted Google Calendar/`.ics` sync), Coding & Dev Monitor (IDE, Git, local dev ports, build status), Classroom/Presentation Timer, Media (Windows SMTC), Game HUD (RTSS FPS), Idle Clock, Live Weather (Open-Meteo, zero API key), Pomodoro, and Custom Wallpaper/GIF.
- **Physical Modem Buttons & Smart Battery Saver:** Live `/proc/kmsg` `hikpd` MENU/POWER button handling + automatic YAFFS2-safe USB-unplug power-off countdown (cancellable via MENU).
- **SIM-less Routed USB Wi-Fi Adapter:** Built-in 2.4 GHz / 5 GHz Broadcom Wi-Fi Extender UI & one-click Windows routing metric toggle (`15` vs `500`).
- **Zero-Firmware-Flash Architecture:** Stock `/system` and `/app` partitions stay untouched; IMEI, SN, MAC, and RF calibration are 100% preserved.

## Quick Install (Windows 10/11 x64 — No Python Required)
1. Download **`BoltE5372Companion-v1.4.0-PnP-Portable-Win64.zip`** below and extract it (or copy `PnP_Portable_Kit/` to the modem's MicroSD card / a USB drive).
2. Connect your Huawei BOLT E5372Ts-620 via USB.
3. Double-click **`Install_MisterDika_PnP.bat`** once (1-click UAC approval) to install the bundled WHQL x64 Huawei drivers, configure safe NIC routing metric (`500`), and register USB Plug-and-Play auto-launch — or double-click **`BoltE5372Companion.exe`** directly.

## Checksums (SHA-256)
```text
d2f15c554e0313dd28854d573158d41273de5b418c64df9ca714712670e4e637  BoltE5372Companion-v1.4.0-PnP-Portable-Win64.zip
35b604b14e448eff0de40b7cfc5d7925c002b45d8d5395110410c1c168556506  bolt-e5372-companion-v1.4.0-github-repo.zip
```

