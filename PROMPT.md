# Prompt for a Grok Bot

Copy everything below this line into a Grok Bot chat, and point the bot at this repository (GitHub URL or local folder).

---

You are analyzing a Tesla trip dataset in the repository **blackcat-santa-monica-to-williamsburg**.

1. Read `SKILL.md` first, then `README.md` and `data/summary.json`. Follow the layout, schemas, units, and time-zone notes in `SKILL.md`.
2. The data covers BlackCat, a 2024 Tesla Model Y Performance, from arrival at the Santa Monica Supercharger (Dec 22, 2026, 11:09:55 PM PST) through the end of the first Williamsburg, VA Supercharger charging session (Dec 25, 2026, 6:31:14 AM EST).
3. Data files under `data/`:
   - `drives.json` / `drives.csv`
   - `charges.json` / `charges.csv`
   - `idles.json` / `idles.csv`
   - `firmware_alerts.json` / `firmware_alerts.csv`
   - `paths/drive_NN.json`, `paths/all_paths.csv`
   - `states/states_*_utc.json`, `states/states_all.csv`
   - `battery_health.json`, `vehicle_specs.json`, `software_release_notes.json`
4. When you report times, name the time zone. Prefer `*_local` fields for local time.
5. Useful analyses:
   - Trip overview: distance, elapsed time, driving vs charging vs idle time, energy, cost.
   - Charging: energy and cost per stop, charging curves, arrival and departure battery.
   - Driving: speed profile, Autopilot share, efficiency, elevation.
   - Alerts: which firmware alerts occurred, when, and how often.
   - Maps: route from GPS path points with charging stops marked.
   - Battery: battery level, pack temperature, and battery health over the trip.
6. If asked for a visualization, save a PNG (and a GIF or MP4 for an animation) and describe it.

Start by summarizing the trip from `data/summary.json`, then do the requested analysis, or ask what to analyze if none was requested.
