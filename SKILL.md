---
name: blackcat-santa-monica-to-williamsburg
description: Load, analyze, and visualize the BlackCat Tessie trip dataset (2024 Tesla Model Y Performance, Santa Monica Supercharger to the end of the first Williamsburg Supercharger charge, Dec 23–25, 2026), including drives, charges, idles, GPS paths, telemetry snapshots, firmware alerts, battery health, and vehicle specs.
---

# BlackCat trip dataset skill

Use this skill when you are pointed at this repository and asked to explore, analyze, summarize, or visualize the trip.

## Dataset overview

- Vehicle: BlackCat, a 2024 Tesla Model Y Performance.
- Start: arrival at the Santa Monica Supercharger, 350 Broadway, Santa Monica, CA. Unix 1798009795 = Dec 22, 2026 11:09:55 PM PST.
- Departure from Santa Monica: Unix 1798012824 = Dec 23, 2026 12:00:24 AM PST.
- Arrival at Williamsburg Supercharger: Unix 1798198208 = Dec 25, 2026 6:30:08 AM EST.
- End: end of the first Williamsburg Supercharger charging session. Unix 1798198274 = Dec 25, 2026 6:31:14 AM EST. The session ran 6:30:22–6:31:14 AM EST.
- Contents: 45 drives, 35 Supercharger sessions (1,064.88 kWh added), 81 idles, 4,493 GPS path points, 6,173 telemetry snapshots, 124 firmware alerts, 30 battery health measurements.
- Distance: 2,697.39 mi.

## Files

| File | What it holds |
|---|---|
| `data/summary.json` | Window boundaries, counts, totals, units, file lists, telemetry gaps |
| `data/drives.json` / `data/drives.csv` | `{ "count", "results": [drive, ...] }` |
| `data/charges.json` / `data/charges.csv` | Charging sessions |
| `data/idles.json` / `data/idles.csv` | Idle periods (parked and not charging) |
| `data/firmware_alerts.json` / `data/firmware_alerts.csv` | Firmware alerts (error and warning codes) |
| `data/paths/drive_NN.json` | GPS path for drive NN, in `points` |
| `data/paths/index.json` | Path file list and point counts |
| `data/paths/all_paths.csv` | All path points, with `drive_number` |
| `data/states/states_YYYY-MM-DD_utc.json` | Telemetry snapshots for one UTC date |
| `data/states/states_all.csv` | All telemetry snapshots |
| `data/battery_health.json` | Battery capacity and max range estimates |
| `data/vehicle_specs.json` | Static vehicle configuration |
| `data/software_release_notes.json` | Release notes for the installed software version |

## Schemas

### Drive
- `drive_number` (1–45), `started_at`, `ended_at` (Unix), `created_at`, `updated_at`
- `started_at_utc`, `ended_at_utc`, `started_at_local`, `ended_at_local`, `start_timezone`, `end_timezone`, `duration_seconds`, `duration_minutes`
- `starting_location`, `ending_location`, `starting_saved_location`, `ending_saved_location` (null in this window), `tag` (null)
- `starting_latitude`, `starting_longitude`, `ending_latitude`, `ending_longitude`
- `starting_odometer`, `ending_odometer`, `odometer_distance`, `autopilot_distance` (miles)
- `starting_battery`, `ending_battery` (percent)
- `average_inside_temperature`, `average_outside_temperature` (°F)
- `average_speed`, `max_speed` (mph)
- `rated_range_used` (miles), `ideal_range_used` (0)
- `energy_used` (kWh), `average_energy_used_wh_per_mi` (Wh/mi)

### Charge
- `charge_number`, time fields, `timezone`, durations, `created_at`, `updated_at`
- `location`, `saved_location` (null), `latitude`, `longitude`
- `is_supercharger`, `is_fast_charger`
- `odometer`, `since_last_charge` (miles)
- `energy_added` (kWh into battery), `energy_used` (kWh from charger)
- `miles_added`, `miles_added_ideal`
- `starting_battery`, `ending_battery`
- `max_range`, `max_ideal_range`, `capacity` (kWh)
- `cost` (USD or null), `cost_per_kwh` (USD or null)

### Idle
- `idle_number`, time fields, `timezone`, durations, `created_at`, `updated_at`
- `location`, `saved_location` (null), `latitude`, `longitude`
- `starting_battery`, `ending_battery`, `rated_range_used`, `ideal_range_used`
- `climate_fraction`, `sentry_fraction` (0–1)
- `energy_used`, `charger_energy_used` (kWh)

### Firmware alert
- `alert_number`, `timestamp`, `timestamp_utc`, `drive_number` (drive containing the alert, or null)
- `name`: alert code, e.g. `APP_w207_autosteerUnavailable`
- `description`, `impact`, `condition`, `clear_condition`
- `customer_facing_messages`: list of display messages
- `audiences`: e.g. customer, service
- `models`: Tesla models the alert definition applies to
- `recent_fleet_count`, `incidence_rate`: fleet-wide statistics for that alert type, not specific to this car

### Path point
- `drive_number`, `timestamp`, `timestamp_utc`, `latitude`, `longitude`, `heading` (degrees or null), `speed` (mph), `battery_level`, `odometer`, `autopilot`

### Telemetry snapshot
- `timestamp`, `timestamp_utc`, `drive_number` (null if not driving)
- `state`, `charging_state` (Disconnected, Charging, Starting, Stopped, Complete, NoPower), `shift_state` (P, R, N, D)
- `battery_level`, `usable_battery_level`, `battery_range`, `ideal_battery_range`
- `latitude`, `longitude`, `elevation` (m), `speed` (mph), `power` (kW)
- `odometer`
- `charge_rate`, `charger_actual_current`, `charger_power`, `charger_voltage`, `charger_phases`
- `charge_energy_added`, `charge_miles_added_rated`, `charge_miles_added_ideal`
- `is_climate_on`, `battery_heater_on`, `locked`, `sentry_mode` (0/1)
- `inside_temp`, `outside_temp` (°F)
- `lifetime_energy_used`, `energy_remaining`
- `pack_current`, `pack_voltage`, `module_temp_min`, `module_temp_max`

### Battery health
- `timestamp`, `timestamp_utc`, `capacity_kwh`, `max_range_mi`, `max_ideal_range_mi`, `odometer_mi`

## Time zones

- California: America/Los_Angeles (PST, UTC-8)
- Arizona: America/Phoenix (MST, UTC-7, no DST)
- New Mexico: America/Denver (MST, UTC-7)
- Texas, Oklahoma, Arkansas, western and middle Tennessee: America/Chicago (CST, UTC-6)
- Eastern Tennessee (Knoxville and east) and Virginia: America/New_York (EST, UTC-5)

State files are split by UTC date.

## Known quirks

- One telemetry gap over 10 minutes: 2026-12-23 12:55:44–14:35:56 UTC, parked asleep at Cibola, AZ.
- Some drives are short repositioning moves.
- Three charging sessions have null cost, including the first Williamsburg session (1.97 kWh).
- One path timestamp in drive 1 has two positions; both are kept.

## Analysis guidance

- Load JSON with Python or pandas; CSVs load directly.
- Join paths, snapshots, and alerts to drives with `drive_number`.
- Efficiency: `energy_used / odometer_distance * 1000` Wh/mi, or use `average_energy_used_wh_per_mi`.
- Charging curves: snapshots with `charging_state == "Charging"`.
- Alerts: group by `name` and plot against the timeline.
- Route maps: `longitude` vs `latitude` from `data/paths/all_paths.csv`.
