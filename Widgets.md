# Widgets

Zoku has 14 widgets. Six are shown by default. Eight are hidden and must be enabled via **right-click tray → Widgets**.

---

## Enabling / Disabling Widgets

Right-click the Zoku tray icon → **Widgets** → click any widget name to toggle it. Visibility is saved per-theme — you can have different widgets enabled in each theme.

---

## Default Widgets (on by default)

### Race Status
Displays current race position, car class and PI rating, and elapsed race time. The right-side badge shows:
- `WAITING FOR RACE` — no telemetry received yet
- `FREE ROAM · S1 900` — in free roam (class and PI shown)
- `S1 900 · REC` — in a race, actively recording (red)
- `FREE ROAM` — race ended

### Gear & Speed
Large gear number and current speed in MPH. Also shows numerical RPM in a smaller column. Gear displays `R` for reverse and `N` for neutral.

### RPM Bar
Horizontal progress bar showing current RPM relative to the engine's idle and max RPM. The redline zone is derived live from the packet's `engineMaxRpm` and `engineIdleRpm` fields — it adapts automatically to every car.

### Throttle / Brake
Two vertical input bars:
- **THR** (green) — throttle 0–100%
- **BRK** (red) — brake 0–100%

### Tire Temps
2×2 grid showing front-left, front-right, rear-left, rear-right tyre temperatures in °F. Colour scale:
- **Blue** — below 140°F (cold, low grip)
- **Green** — 140–200°F (optimal range)
- **Yellow** — 200–240°F (getting hot)
- **Red** — above 240°F (overheating)

### Suspension
Four vertical bars showing per-corner compression as a percentage of maximum travel (FL, FR, RL, RR). Bars blend purple/cyan normally and turn solid red at 98–100% compression (bottoming out indicator).

Below each bar: **rolling 30-second maximum** compression — useful for spotting which corner is working hardest over a stint.

---

## Optional Widgets (hidden by default)

### G-Force
Two horizontal bars:
- **LAT** — lateral G (left/right) — centred, extends left or right
- **LONG** — longitudinal G (accel/brake) — centred, extends forward or back

### Lap Times
Three rows: best lap (green), last lap, and current in-progress lap. Format: `M:SS.mmm`. Best lap is cleared between sessions.

### Boost / Power / Torque
Three readouts:
- **BOOST** in psi (negative = vacuum)
- **POWER** in horsepower
- **TORQUE** in lb-ft

All derived directly from the FH6 telemetry stream — accurate to whatever the game reports for your current car and tuning.

### Steering
Centred horizontal bar showing steering direction and percentage. Extends left or right from centre. Useful for reviewing corner entry and tracking understeer/oversteer tendency.

### Clutch / Handbrake
Two input bars mirroring the Throttle/Brake layout:
- **CLT** — clutch engagement 0–100%
- **HBK** — handbrake 0–100%

### Tire Slip Ratio
2×2 grid matching the Tire Temps layout but showing slip ratio per corner. Colour scale:
- **Green** — tyre is gripping
- **Yellow/Orange** — moderate slip
- **Red** — heavy slip (spinning) or heavy lock (braking)

### Wheel Speeds
2×2 grid showing rotational wheel speed in rad/s per corner. Colour coding:
- **Red** — wheel spinning significantly faster than others (wheelspin)
- **Blue** — wheel significantly slower than others (locking under braking)

### Fuel Level
Horizontal bar showing fuel level as a percentage. Colour scale:
- **Green** — above 25%
- **Yellow** — above 10%
- **Red** — below 10%

---

## Widget IDs (for config.json editing)

| Widget | ID |
|--------|----|
| Race Status | `w-race` |
| Gear & Speed | `w-stats` |
| RPM Bar | `w-rpm` |
| Throttle / Brake | `w-inputs` |
| Tire Temps | `w-tires` |
| Suspension | `w-suspension` |
| G-Force | `w-gmeter` |
| Lap Times | `w-laptimes` |
| Boost/Power/Torque | `w-boost` |
| Steering | `w-steering` |
| Clutch/Handbrake | `w-clutch` |
| Tire Slip Ratio | `w-tireslip` |
| Wheel Speeds | `w-wheelspeed` |
| Fuel Level | `w-fuel` |

See [[Configuration Reference]] for how to use these in `config.json`.
