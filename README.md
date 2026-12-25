# Global Capitals & Climate Snapshot (2026)

A two-API data curation and exploratory analysis project built after studying CampusX's API-to-DataFrame workflow, upgraded with raw JSON backups, chunked fetching, timeout/retry handling, merge assertions, and separate chart exports.

## Data Sources
- **Country & Capital Metadata:** World Bank Countries API (`api.worldbank.org/v2/country`)
- **30-Day Daily Weather:** Open-Meteo Archive API (`archive-api.open-meteo.com/v1/archive`)

## Repository Structure
- `notebooks/01_step_by_step.ipynb` — Step-by-step extraction, validation, and EDA notebook with Hinglish crux notes
- `data/capitals_weather_snapshot.csv` — Final curated dataset (1 row per capital)
- `images/region_temp_boxplot.png` — Regional 30-day mean max temperature distribution
- `images/latitude_vs_temp_scatter.png` — Latitude vs. 30-day mean max temperature sanity check
- `images/capitals_climate_overview.png` — Combined side-by-side overview figure
- `.gitignore` — Excludes checkpoints, caches, and raw JSON backups

## Pipeline Steps
1. Set a rolling 30-day weather window (accounting for archive lag) and output directories.
2. Fetch and flatten country metadata and capital coordinates; filter out aggregates/missing coordinates, save raw JSON locally, and deduplicate on `iso3`.
3. Fetch 30-day daily weather in chunks with explicit timeouts, error logging (`failed`), and polite rate-limit pacing, then aggregate to 1 row per capital.
4. Inner-merge on `iso3`, engineer `diurnal_range_c`, run uniqueness/null/physics assertions, and export
