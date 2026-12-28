# BlackCat trip: Santa Monica Supercharger to the first Williamsburg Supercharger charge

Tessie trip data for a cross-country drive by **BlackCat**, a 2024 Tesla Model Y Performance, from the Santa Monica, California Supercharger to the end of the first charging session at the Williamsburg, Virginia Supercharger, December 23–25, 2026.

## Trip summary

| | |
|---|---|
| Start | Arrival at the Santa Monica Supercharger, 350 Broadway, Santa Monica, CA (public Supercharger): **Dec 22, 2026, 11:09:55 PM PST** (Dec 23, 2:09:55 AM EST) |
| Departure | Left the Santa Monica Supercharger: **Dec 23, 2026, 12:00:24 AM PST** (3:00:24 AM EST) |
| Arrival | Williamsburg Supercharger, 834 Merrimac Trail, Williamsburg, VA: **Dec 25, 2026, 6:30:08 AM EST** |
| End | End of the **first** Williamsburg Supercharger charging session: **Dec 25, 2026, 6:31:14 AM EST** (that session ran 6:30:22–6:31:14 AM EST, 1.97 kWh) |
| Elapsed | 52.36 hours |
| Distance | 2,697.39 mi (sum of drives; odometer delta 2,697.40 mi) |
| Drives | 45 |
| Charging sessions | 35, all Supercharger, 1,064.88 kWh added |
| Known charging cost | $478.96 (3 short sessions have no cost recorded) |
| Idles (parked, not charging) | 81 |
| GPS path points | 4,493 |
| Telemetry snapshots | 6,173 |
| Firmware alerts (error/warning codes) | 124 |
| Battery health measurements | 30 |
| Driving / charging / idle time | 36.10 h / 13.70 h / 2.64 h |
| Battery | 37% on arrival in Santa Monica, 95% at departure, 16% on arrival in Williamsburg, 19% at the end of the first Williamsburg charge |

Route: Santa Monica, CA → Indio, CA → Arizona (Cibola, Salome, Goodyear, Payson, Holbrook) → New Mexico (Gallup, Milan, Albuquerque, Santa Rosa, Tucumcari) → Texas (Amarillo, Shamrock) → Oklahoma (Elk City, Calumet, Oklahoma City, Shawnee, Henryetta) → Arkansas (Alma, Conway, Brinkley, West Memphis) → Tennessee (Memphis, Wildersville, Nashville, Crossville, Knoxville) → Virginia (Bristol, Wytheville, Bedford, Farmville, Williamsburg).

### Window boundaries

- **Start.** The latest stop in Santa Monica before the trip was the Supercharger at 350 Broadway. The car arrived at 11:09:55 PM PST on Dec 22, charged from 11:10 PM PST to 12:00 AM PST, and left at 12:00:24 AM PST on Dec 23. The dataset starts at that arrival, so the Santa Monica charging session is included. Earlier Santa Monica stops that night are not included.
- **End.** The car arrived at the Williamsburg Supercharger at 6:30:08 AM EST on Dec 25. The first charging session there started at 6:30:22 AM EST and ended at **6:31:14 AM EST**. The dataset ends at 6:31:14 AM EST. The second Williamsburg session (6:31:26–6:37:43 AM EST), the loop around Williamsburg, the third session (6:50:42–7:14:26 AM EST), and everything later are excluded.
- Both endpoints are public Superchargers.

## Repository layout

~~~
.
├── README.md
├── LICENSE                           # MIT No-Claude / No-AI License (MITNCL) with Grok & SpaceX Exception
├── SKILL.md                          # skill for a Grok Bot pointed at this repo
├── PROMPT.md                         # ready-to-use prompt for a Grok Bot
├── DATA-NOTE.md                      # data notes and endpoint coverage
├── .gitignore
└── data/
    ├── summary.json                  # window, counts, totals, units, file index
    ├── drives.json / .csv            # 45 drives
    ├── charges.json / .csv           # 35 charging sessions
    ├── idles.json / .csv             # 81 idle periods
    ├── firmware_alerts.json / .csv   # 124 firmware alerts (error/warning codes)
    ├── battery_health.json           # 30 battery health measurements
    ├── vehicle_specs.json            # static vehicle configuration
    ├── software_release_notes.json   # release notes for the installed software version
    ├── paths/
    │   ├── index.json
    │   ├── drive_01.json … drive_45.json
    │   └── all_paths.csv
    └── states/
        ├── states_2026-12-23_utc.json
        ├── states_2026-12-24_utc.json
        ├── states_2026-12-25_utc.json
        └── states_all.csv
~~~

## Tessie endpoint coverage

| Endpoint | Result |
|---|---|
| `/{vin}/drives` (JSON and CSV) | Included: 45 drives. CSV adds saved-location labels (all empty) and average Wh/mi, which are merged in. |
| `/{vin}/path` per drive, details on, simplification off | Included: 4,493 points. Per-drive requests include short drives that a whole-window request omitted. |
| `/{vin}/charges` (JSON and CSV) | Included: 35 sessions. CSV adds saved-location label (all empty) and cost per kWh, merged in. |
| `/{vin}/idles` (JSON and CSV) | Included: 81 idles. JSON has climate and sentry fractions; CSV adds saved-location label (all empty). |
| `/{vin}/states` interval=1, condense=false | Included: 6,173 snapshots. Condensed output has the same fields. |
| `/{vin}/firmware_alerts` | Included: 124 alerts in the window. |
| `/{vin}/battery_health` | Included: 30 measurements in the window. |
| `/{vin}/state` | Static vehicle configuration and software version, in `vehicle_specs.json`. |
| `/{vin}/release_notes/{version}` | Included: public release notes for the installed version. |
| `/{vin}/battery`, `/{vin}/tire_pressure`, `/{vin}/location`, `/{vin}/weather`, `/{vin}/status`, `/{vin}/consumption_since_charge`, `/{vin}/last_idle_state` | Current-only values from Dec 26, after the trip. Not included because they are outside the trip window. |
| `/{vin}/map` | Current location image. Not included. |
| `/charging_invoices` | Returned no results, and invoices can contain billing details. Not included. |
| `/{vin}/drivers`, `/{vin}/roles`, `/{vin}/invitations`, `/{vin}/plate` | Personal or account data. Not included. |
| `/{vin}/fleet_telemetry_config` | Telemetry streaming configuration, not trip data. Not included. |
| `/{vin}/alerts`, `/{vin}/service_alerts` | Not Tessie endpoints (404). Firmware alerts are the alert history Tessie provides. |

## Data notes

- Timestamps: `started_at`, `ended_at`, and `timestamp` are Unix seconds. `*_utc` fields are ISO 8601 UTC. `*_local` fields are ISO 8601 local time with offset. The route crosses Pacific, Arizona (MST, no DST), Mountain, Central, and Eastern time.
- Units: miles, mph, °F, kWh, battery percent, heading in degrees. Elevation is meters.
- Telemetry snapshots were requested with `interval=1` in 6-hour chunks and de-duplicated by timestamp. One gap longer than 10 minutes: Dec 23, 12:55:44–14:35:56 UTC (5:55–7:35 AM MST), while the car was parked and asleep at Cibola, AZ. A direct re-query returned no additional points.
- `drive_number`, `charge_number`, `idle_number`, and `alert_number` are sequential numbers assigned for this dataset.
- `created_at` and `updated_at` are Tessie record bookkeeping times. `updated_at` can be later than the trip window because Tessie updated the record afterward; it carries no location.
- State files are split by UTC date.

## Push to GitHub

~~~bash
cd blackcat-santa-monica-to-williamsburg
git status
gh repo create blackcat-santa-monica-to-williamsburg --public --source=. --remote=origin --push
# or, with an existing empty GitHub repo:
# git remote add origin git@github.com:<account>/blackcat-santa-monica-to-williamsburg.git
# git push -u origin main
~~~

## Use with a Grok Bot

Point a Grok Bot at the GitHub repo or this folder and give it the prompt in [PROMPT.md](PROMPT.md). [SKILL.md](SKILL.md) describes the layout, schemas, units, and time zones.

## License

This repository is licensed under the [MIT No-Claude / No-AI License (MITNCL) with Grok & SpaceX Exception](LICENSE). The standard MIT permissions apply, except that Claude (Anthropic) and all other AI platforms, models, agents, and services may not use the Materials without prior written permission from the copyright holder. Grok (including Grok Bot and xAI's Grok models, agents, APIs, and services) and SpaceX are expressly excepted and may use the Materials. Copies or substantial portions must retain the copyright notice and the license text.
