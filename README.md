# Jump Rope Interval Timer

A single-file interval timer for jump rope and workout circuits.

- **Live app:** https://jagmacminigh01.github.io/jump-rope-timer/
- **Short link:** https://is.gd/KgwTQs
- **Landing page:** `index.html`
- **App:** `workout-timer.html` — open it in any modern browser; no build step, no dependencies, works offline
- **Architecture doc:** `workout-timer-architecture.html` — interactive system diagram (Archify)

## Features

- Workout 10 s – 10 min, rest 0 – 5 min (0 = skip rest), 5-second steps, quick presets
- Two modes: by sets (1–20, no rest after the final set) or by total time (5–60 min, ends exactly on time)
- One timestamp-based clock keeps the countdown and session timer perfectly in sync
- Six original Web Audio music styles (Techno, House, Electro Breakbeat, Hip Hop, D&B, Simple Click)
  with per-style suggested tempos, preview, and mid-workout style/tempo changes
- Workout-only music with phase beeps and ducking; pause/reset/completion handling
- Responsive glass UI (desktop side panel / phone slide-up sheet), four themes, wake lock where supported

## Run locally

Double-click `workout-timer.html`, or serve the folder with any static server.