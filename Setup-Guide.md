# Setup Guide

## Requirements

- Windows 10 or 11
- Forza Horizon 6 (PC) — Steam or Xbox/Game Pass
- Borderless Windowed display mode in FH6

---

## Step 1 — Configure FH6 Data Out

In-game: **Settings → HUD & Gameplay → Data Out**

| Setting | Value |
|---------|-------|
| Data Out | **On** |
| IP Address | `127.0.0.1` |
| Port | `20777` |
| Data Out Packet Format | **Car Dash** |

> **Important:** The format must be **Car Dash**, not Sled. Sled format omits the lap number field that Zoku uses for race detection.

Save and return to gameplay. Zoku starts receiving data automatically.

---

## Step 2 — Borderless Windowed Mode

Overlays cannot render over Exclusive Fullscreen. Set the game to:

**Settings → Video → Display Mode → Borderless Windowed**

---

## Step 3 — Install Zoku

1. Download the latest `Zoku Setup x.x.x.exe` from the [Releases page](https://github.com/pyro262/zoku/releases/latest)
2. Run the installer and follow the prompts
3. Choose your install directory (default is `C:\Program Files\Zoku`)
4. Launch Zoku from the Start Menu or desktop shortcut

A tray icon appears in the bottom-right taskbar. The overlay starts hidden and appears automatically when FH6 is the active window.

---

## First Launch

1. Start FH6
2. The overlay appears automatically once Zoku detects the game is in focus
3. Default widgets (Race Status, Gear/Speed, RPM, Throttle/Brake, Tire Temps, Suspension) appear when the first telemetry packet arrives
4. During free roam, the Race Status bar shows `FREE ROAM · <class><PI>`
5. Enter a race — recording starts automatically and the badge changes to `REC`

---

## Optional — Start with Windows

To have Zoku launch at login:

Right-click tray icon → **Settings** → enable **Start with Windows**

Zoku will start silently in the tray and appear only when FH6 sends data.

---

## Verifying Data Out is Working

If the Race Status bar says `WAITING FOR RACE` even while in free roam, Zoku is not receiving packets. Check:

1. Data Out is **On** in FH6 settings
2. IP is exactly `127.0.0.1`
3. Port is `20777`
4. Format is **Car Dash**
5. Try restarting Zoku after changing FH6 settings

See [[Troubleshooting]] for more.
