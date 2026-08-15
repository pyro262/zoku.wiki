# Known Issues

Current limitations and open problems. See [open issues](https://github.com/pyro262/zoku/issues) for live status — and please file a new issue if you hit something not listed here.

---

## Open

### Mixed display scaling may mis-size the overlay
**Affects:** multi-monitor setups where monitors use *different* Windows scale percentages (Settings → Display → Scale, e.g. one at 125% and another at 100%).

The overlay is a single window spanning all displays. Windows assigns one DPI per window, so when monitors use different scale factors the overlay cannot map perfectly onto every screen — coverage may fall short or overshoot on some monitors. All monitors at the same scale (any value) work correctly.

**Workaround:** set all monitors to the same scale percentage.
**Planned fix:** one overlay window per display ([#3](https://github.com/pyro262/zoku/issues/3)). If you hit this, comment there with your monitor layout and scale percentages — real-world reports drive the priority.

### Exterior / Interior theme vertical spacing is approximate
Widget y-offsets in the Exterior and Interior presets are hardcoded and may leave uneven gaps depending on which optional widgets are enabled. The Default theme auto-stacks correctly. Tracked in [#2](https://github.com/pyro262/zoku/issues/2).

**Workaround:** unlock the overlay (tray → Unlock) and drag widgets where you want them — positions persist.

### No auto-update
New versions must be downloaded and installed manually from the [releases page](https://github.com/pyro262/zoku/releases/latest). Auto-update via GitHub Releases is planned ([#1](https://github.com/pyro262/zoku/issues/1)).

---

## Fixed — action may be needed after upgrading

### Overlay never appears, or stays hidden after alt+tab (fixed in v0.3.2)
Up to v0.3.1 the focus watcher could not read the foreground window's process name (it wrote to `$pid`, a read-only PowerShell variable), so Forza was only ever detected by window title. Installs whose window title didn't match saw the overlay hide two seconds after launch and never return, including after alt+tabbing back into the game. Fixed in [v0.3.2](https://github.com/pyro262/zoku/releases/tag/v0.3.2) — no config changes needed, just upgrade.

### No Start Menu uninstall entry (fixed in v0.3.2)
Up to v0.3.1 the uninstaller was only reachable via Windows Settings → Apps, or by running `Uninstall Zoku.exe` directly from the install folder (`%LOCALAPPDATA%\Programs\zoku` by default). From v0.3.2 the Start Menu has a `Zoku` folder containing both `Zoku` and `Uninstall Zoku`, and uninstalling closes the tray app first so no files are left behind.

### Overlay clamped to one monitor (fixed in v0.3.1)
On multi-monitor setups, versions up to v0.3.0 created the overlay window anchored on the top-left-most monitor but sized to roughly a single monitor, so widgets could not be dragged onto other displays and the game's monitor was only partially covered. Fixed in [v0.3.1](https://github.com/pyro262/zoku/releases/tag/v0.3.1).

### Widget positions saved on the wrong monitor (v0.2.8–v0.3.0)
Preset-positioning bugs in v0.2.8–v0.3.0 could save widget positions pointing at the wrong monitor. Upgrading does not move already-saved positions.

**Fix:** close Zoku, open `%APPDATA%\Zoku\config.json`, delete the affected theme's key under `widgetLayouts`, restart — the preset recalculates on the correct display.
