# Troubleshooting

---

## Overlay Not Showing

1. **Press `Ctrl+Shift+F6`** — the overlay may be toggled off
2. **Check display mode** — game must be in Borderless Windowed, not Exclusive Fullscreen (Settings → Video → Display Mode)
3. **Check focus** — Zoku hides when FH6 is not the active window; click on the FH6 window to bring it back
4. **Check tray icon** — if Zoku crashed silently, no tray icon appears; relaunch it

---

## No Telemetry ("WAITING FOR RACE" in Free Roam)

Verify in FH6: **Settings → HUD & Gameplay → Data Out**

- Data Out: **On**
- IP Address: `127.0.0.1`
- Port: `20777`
- Format: **Car Dash** (not Sled)

Try restarting Zoku after changing settings. On rare occasions, Windows Defender Firewall blocks localhost UDP — add Zoku to firewall exceptions to test.

---

## Sprint / Point-to-Point Races Not Recording

Confirm **Data Out Packet Format is Car Dash, not Sled**. The Sled format omits the lap number field that Zoku uses for race detection.

---

## GPS Track Looks Wrong or Cuts Short

This happens if Zoku was force-closed mid-race. Sessions ended normally (via `raceEnd`) have trailing dead frames trimmed before saving. No repair for existing files — future sessions will save correctly (fixed in v0.2.1).

---

## Widgets Missing After Update

New widgets added in each update are hidden by default. Re-enable via **right-click tray → Widgets**.

---

## Overlay Showing on Wrong Monitor

Zoku sizes its window to the **primary display**. Set the monitor running FH6 as your Windows primary display (Display Settings → your monitor → Make this my main display).

---

## Config File Corrupted

1. Close Zoku
2. Delete `%APPDATA%\Zoku\config.json`
3. Restart Zoku — a fresh default config will be created

You will lose saved widget positions and settings.

---

## Uninstall

Use **Windows Settings → Apps → Zoku → Uninstall**. Your session files (`Documents\Zoku\sessions\`) and config (`%APPDATA%\Zoku\`) are not removed automatically — delete them manually for a clean removal.
