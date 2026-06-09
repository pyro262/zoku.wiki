# Themes & Layouts

---

## The Three Themes

Zoku has three themes optimised for different camera styles. Switch via **right-click tray → Theme**.

### Default
All visible widgets stack into a **single merged panel** in the top-left corner. The panel background auto-sizes to cover all enabled widgets.

In Default theme, **dragging any widget handle moves all visible widgets together as a group** — the relative positions are locked. This makes it easy to reposition the entire HUD without re-aligning individual widgets.

Best for: any camera angle; recommended starting point.

### Exterior
Widgets are spread across the screen. Tires and suspension are placed more centrally; stats are distributed to avoid blocking the driver.

Best for: chase camera, drone camera, bumper camera.

### Interior
Minimal horizontal strip anchored toward the bottom of the screen. Stats and inputs are arranged to stay out of the instrument cluster area. Inputs (throttle/brake) are offset to the right.

Best for: cockpit camera, hood camera, in-car recording.

---

## Theme Cycle Hotkey

`Ctrl+Shift+F7` cycles through the three themes in order: **Default → Exterior → Interior → Default**.

- **Auto-switch on:** the hotkey applies a temporary override. Auto-switch resumes automatically on the next race start or race end.
- **Auto-switch off:** the switch is permanent.

---

## Auto-Switch Themes

Auto-switch automatically swaps themes when a race starts and ends.

**Enable:** right-click tray → **Settings** → enable **Auto-switch theme on race**

Configure two independent themes:
- **Free-roam theme** — active during free roam (default: Default)
- **Race theme** — active during races (default: Interior)

The switch happens the moment race detection triggers (`lapNumber > 0 && currentRaceTime > 0`).

---

## Drag Layout

### Unlock / Lock

Right-click tray → **Unlock** to enter drag mode. Each widget shows an amber drag handle (`⠿`) at the top. Drag to reposition. Right-click tray → **Lock** when done.

**Default theme:** dragging any widget handle moves all visible widgets as a unit.

**Exterior/Interior themes:** each widget moves independently. Widget edges snap to other widgets' edges at a 10 px threshold (X and Y axes snap independently).

Positions are saved automatically on mouseup and persist across restarts.

### Confinement

Right-click tray → **Confine widgets to screen: On/Off** (default: On). When on, widgets are clamped to screen bounds on mouseup — they cannot be dragged off-screen.

### Position Persistence

Widget positions are stored **per theme** in `%APPDATA%\Zoku\config.json` under `widgetLayouts[theme][widgetId]`.

Switching themes always restores the last position you set for each widget in that theme. There is no auto-reset on theme switch — if you want a theme's layout reset to defaults, see [[Configuration Reference]].

---

## Resetting a Theme Layout

To reset a theme to its preset default positions:

1. Close Zoku
2. Open `%APPDATA%\Zoku\config.json` in a text editor
3. Find the `"widgetLayouts"` key
4. Delete the sub-key for the theme you want to reset (e.g., `"default"`, `"exterior"`, or `"interior"`)
5. Save and restart Zoku

The preset positions will be applied on next launch.
