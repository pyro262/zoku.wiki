# FAQ

See the full [FAQ in the main repository](https://github.com/pyro262/zoku/blob/main/docs/faq.md).

---

## Quick Answers

**Overlay not showing?** Press `Ctrl+Shift+F6`, check Borderless Windowed mode, click on the FH6 window to give it focus.

**No data / "WAITING FOR RACE"?** Verify Data Out is On, IP is `127.0.0.1`, port is `20777`, format is Car Dash.

**Races not recording?** Confirm packet format is Car Dash, not Sled.

**Widgets missing after update?** Right-click tray → Widgets → re-enable them (new widgets are hidden by default).

**How to move widgets?** Right-click tray → Unlock → drag amber handles → Lock when done.

**How to reset a layout?** Delete the theme key from `%APPDATA%\Zoku\config.json` and restart Zoku.

**Does Zoku send data anywhere?** No. Reads UDP from localhost only, writes session files locally. No telemetry, no analytics, no network calls.
