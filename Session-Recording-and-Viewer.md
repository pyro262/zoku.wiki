# Session Recording & Viewer

---

## What Gets Recorded

Zoku records automatically when you enter **any race event** — circuit races, sprints, point-to-point, drag events. It stops when the race ends. Nothing is recorded during free roam.

Recording starts the moment race detection triggers: `lapNumber > 0 && currentRaceTime > 0`. A 3-second debounce on race end prevents false stops between laps.

---

## Where Files Are Saved

```
Documents\Zoku\sessions\session_<timestamp>.json
```

Files are named with a Unix millisecond timestamp for chronological sorting.

---

## Session File Format

Each session is a JSON object with a `frames` array. One frame per 50ms.

| Field | Unit | Description |
|-------|------|-------------|
| `t` | ms (Unix) | Absolute timestamp |
| `spd` | m/s | Speed |
| `rpm` | RPM | Engine RPM |
| `gear` | int | 0=Reverse, 11=Neutral, 1–10=forward gears |
| `thr` | 0–255 | Throttle input |
| `brk` | 0–255 | Brake input |
| `ttFL/FR/RL/RR` | °F | Tyre temperatures |
| `suFL/FR/RL/RR` | 0.0–1.0 | Normalised suspension compression |
| `lap` | int | Current lap number |
| `x/y/z` | m | World position (GPS) |

---

## Session Viewer

Open sessions from **right-click tray → Open sessions folder**, or double-click a `.json` file.

### Playback Controls

| Control | Action |
|---------|--------|
| Play / Pause button | Toggle playback |
| Seek scrubber | Click or drag to jump to any point in the session |
| Speed buttons | 0.25× / 0.5× / 1× / 2× / 4× playback |

### GPS Map

The GPS map renders the full world-space track using the X/Z coordinates from each frame.

| Interaction | Action |
|------------|--------|
| Left-click drag | Pan |
| Scroll wheel | Zoom in/out |
| Double-click | Reset to fit (shows full track) |

A position marker moves along the track in sync with the scrubber. The full track is drawn as a line; the active segment up to the current position is highlighted.

---

## Tips

- **No recording / corrupt tracks** — confirm Data Out format is Car Dash, not Sled
- **Comparing sessions** — session files are plain JSON; you can diff them or import into external tools for deeper analysis
