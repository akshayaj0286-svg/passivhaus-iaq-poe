# Passivhaus apartment block: winter post-occupancy evaluation (POE)

Do low-energy buildings perform as designed once people move in? This project
takes three months of raw sensor data from a 90-apartment block, cleans it, and
turns it into a report a building owner can act on.

It mirrors a real monitoring workflow end to end:

**raw LoRaWAN export → data quality checks → cleaning log → per-flat metrics →
charts → technical POE report + half-page client summary → SQL for follow-up**

> **The data is synthetic.** Real POE data is confidential, so
> [`simulate.py`](src/poe/simulate.py) generates a realistic dataset, *including
> the faults you meet on site* (gateway outages, flat batteries, sentinel values,
> spikes, a stuck sensor, CO2 drift, a mislabelled channel, a meter swap). The
> faults are written to a ground-truth file, so the tests can check that the
> cleaning finds them.

![CO2 ranking](outputs/figures/03_co2_ranking.png)

## Key findings (from the generated data)

| | |
|---|---|
| Hours at 18-25 degC | **97%** (median 21.8 degC) |
| Hours with CO2 at or below 1000 ppm | **94%** |
| Flats needing a ventilation check | **10 of 90**, CO2 builds up overnight |
| Flats running warm | **4**, and warmer flats use ~5% more energy per degC |
| Occupant survey vs sensors | air-freshness ratings track measured CO2 (Spearman rho = -0.67) |
| Usable data after cleaning | **99.3%** |

- 📄 **[Half-page client summary](outputs/client_summary.md)**: plain English, for a non-technical owner
- 📊 **[Full POE report](outputs/POE_report.md)**: method, data quality log, all charts, flats for follow-up
- 🧾 [Data quality log](outputs/data_quality_log.csv): one row per issue, with the action taken
- 🗄️ [SQL results](outputs/sql_results.md): queries in [`sql/queries.sql`](sql/queries.sql)

## Data quality: what was checked and how

| Check | Method | Found |
|---|---|---|
| Completeness | Readings placed on a full 15-min grid so gaps are explicit; gaps > 2 h logged | 17 gaps (a floor-wide gateway outage, 2 flat batteries) |
| Physical range | Fixed limits per channel (e.g. CO2 350-5000 ppm) | 24 sentinel values (65535, -273.1, 85.0) |
| Spikes | Robust z-score against a rolling median (MAD-based, so spikes can't hide themselves) | 30 / 30 planted |
| Stuck sensor | Identical readings for 24 h+, ignoring lost packets | 1 |
| Mislabelled channel | Temperature reading ~49, humidity ~22 → decoder swapped the fields | 1, swapped back |
| CO2 drift | Track each sensor's empty-flat baseline against the building median; fit a "flat, then rising" hinge line | 2, onset within 1-2 days, trend removed |
| Meter reset | Negative step in a cumulative energy register | 1 |

![Drift correction](outputs/figures/02_co2_drift_correction.png)

The drift check has to tell a **drifting sensor** (baseline creeping up week after
week) apart from a **badly ventilated flat** (baseline high but steady), and it
leaves out days when every flat's baseline rises together (the Christmas break).

## Project structure

```
├── src/poe/
│   ├── config.py      thresholds and physical limits, in one place
│   ├── simulate.py    synthetic dataset with planted faults
│   ├── quality.py     data quality checks + cleaning, each returns an issue log
│   ├── analysis.py    per-apartment metrics, flags, survey link
│   ├── figures.py     report charts (matplotlib)
│   ├── report.py      Markdown report + client summary (numbers filled from the data)
│   ├── pipeline.py    runs everything
│   └── sql_demo.py    loads clean data into SQLite and runs sql/queries.sql
├── sql/               schema (maps onto PostgreSQL/TimescaleDB) and named queries
├── tests/             unit tests + "did we find the planted faults?" tests
├── data/raw/          generated input (long-format export, meters, survey)
├── data/clean/        hourly cleaned data
└── outputs/           reports, figures, metrics, quality log
```

## Run it

```bash
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -e ".[dev]"

python -m poe.simulate      # regenerate the raw data (optional, it's committed)
python -m poe.pipeline      # quality checks → metrics → figures → reports
python -m poe.sql_demo      # build outputs/poe.sqlite and run the SQL queries
pytest                      # 14 tests
```

The full run, including regenerating the data, takes under 30 seconds on a laptop.

## Choices worth explaining

- **Gaps are not filled in.** Only holes of 30 minutes or less are interpolated.
  Inventing two days of CO2 for a flat would make the report look complete and
  be wrong.
- **Every change is logged.** The quality log says what was removed or corrected,
  where, and why, so a reviewer can check it.
- **Thresholds live in one file.** 18/25 degC, 40-60% RH and 1000/1400 ppm are
  project defaults; a different client brief means editing `config.py`.
- **The report text is generated from the numbers,** including whether a finding
  holds. For example, the boost-mode sentence changes if boost users don't in fact
  have lower CO2 (in this dataset they don't, and the report says so).
- **A test caught a real bug.** Swapping two columns through a partial MultiIndex
  `.loc` with a 2-D array silently copied one column into both. The fix and the
  reason are in `quality.swap_channels`.

## Limits

One sensor per flat (living area), so bedrooms overnight may be worse than shown.
The energy-temperature relationship is a simple fit across flats, not a causal
model. And the data is synthetic: it shows the method, not a real building.

## Stack

Python (pandas, NumPy, matplotlib), SQL (SQLite; schema written to port to
PostgreSQL/TimescaleDB), pytest.
