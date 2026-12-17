# FitBit Consumer Wearable Daily Activity, Sleep & Heart-Rate Telemetry

> Anonymized wearable fitness tracker time-series covering steps, calories, sleep stages, and heart rate — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-12,240,558-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-17-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`12,240,558` total rows, `17.4 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/fitbit-wearable-activity-telemetry/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `heartrate_seconds_merged.parquet` | 2,483,658 | 7.40 MB | [Download Parquet](https://github.com/everyinfra/fitbit-wearable-activity-telemetry/releas |
| `minuteCaloriesNarrow_merged.parquet` | 1,445,040 | 1.62 MB | [Download Parquet](https://github.com/everyinfra/fitbit-wearable-activity-telemetry/releas |
| `minuteCaloriesNarrow_merged.parquet` | 1,325,580 | 1.54 MB | [Download Parquet](https://github.com/everyinfra/fitbit-wearable-activity-telemetry/releas |
| `minuteMETsNarrow_merged.parquet` | 1,445,040 | 1.43 MB | [Download Parquet](https://github.com/everyinfra/fitbit-wearable-activity-telemetry/releas |
| `minuteStepsNarrow_merged.parquet` | 1,445,040 | 1.42 MB | [Download Parquet](https://github.com/everyinfra/fitbit-wearable-activity-telemetry/releas |
| `minuteIntensitiesNarrow_merged.parquet` | 1,445,040 | 1.19 MB | [Download Parquet](https://github.com/everyinfra/fitbit-wearable-activity-telemetry/releas |
| `minuteMETsNarrow_merged.parquet` | 1,325,580 | 1.43 MB | [Download Parquet](https://github.com/everyinfra/fitbit-wearable-activity-telemetry/releas |
| `minuteStepsNarrow_merged.parquet` | 1,325,580 | 1.35 MB | [Download Parquet](https://github.com/everyinfra/fitbit-wearable-activity-telemetry/releas |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `heartrate_seconds_merged.parquet` | 2,483,658 | 7.40 MB | Id, Time, Value |
| `minuteCaloriesNarrow_merged.parquet` | 1,445,040 | 1.62 MB | Id, ActivityMinute, Calories |
| `minuteCaloriesNarrow_merged.parquet` | 1,325,580 | 1.54 MB | Id, ActivityMinute, Calories |
| `minuteMETsNarrow_merged.parquet` | 1,445,040 | 1.43 MB | Id, ActivityMinute, METs |
| `minuteStepsNarrow_merged.parquet` | 1,445,040 | 1.42 MB | Id, ActivityMinute, Steps |
| `minuteIntensitiesNarrow_merged.parquet` | 1,445,040 | 1.19 MB | Id, ActivityMinute, Intensity |
| `minuteMETsNarrow_merged.parquet` | 1,325,580 | 1.43 MB | Id, ActivityMinute, METs |
| `minuteStepsNarrow_merged.parquet` | 1,325,580 | 1.35 MB | Id, ActivityMinute, Steps |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/fitbit-wearable-activity-telemetry/releases/download/v2026.12/heartrate_seconds_merged.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("heartrate_seconds_merged.parquet")
```

## Schema Preview (`heartrate_seconds_merged.parquet`)

| Column | Parquet Type |
| --- | --- |
| `Id` | `VARCHAR` |
| `Time` | `VARCHAR` |
| `Value` | `VARCHAR` |

## Need Live / Today's Fresh Data?

This repository ships historical cleaned snapshots in Parquet for free. Pair wearable usage benchmarks with live Amazon & TikTok Shop fitness device reviews via EveryInfra.

```bash
export EVERYINFRA_API_KEY="your_key"   # Free starter tier: https://everyinfra.com/?ref=g3-gh-fitbit-a&utm_source=github&utm_medium=dataset&utm_campaign=fitbit-wearable-activity-telemetry
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset arashnic/fitbit and original public platform records) and enriched with reproducible refresh tooling._
