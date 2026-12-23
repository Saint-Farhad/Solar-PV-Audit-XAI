# Dataset Documentation & Placement Instructions

## Overview

This study uses a 34-day, 15-minute-resolution operational photovoltaic (PV) telemetry benchmark covering two utility-scale solar plants (Plant 1 and Plant 2), each with 22 inverters and site-level meteorological sensors (May 15, 2020 – June 17, 2020).

- **Expected Source:** [Solar Power Generation Data (Kaggle)](https://www.kaggle.com/datasets/anikannal/solar-power-generation-data)

## Licensing & Redistribution Notice

- **Dataset redistribution permission remains unverified.**
- **This repository does not currently distribute raw or processed datasets.**

Users must obtain the raw CSV files directly from the original source and verify applicable terms of use before running the pipeline.

## Expected Raw Files (`data/raw/`)

Place the four downloaded CSV files in `data/raw/` with these exact filenames and expected SHA-256 checksums:

| Filename | Size (Bytes) | Expected SHA-256 |
| :--- | ---: | :--- |
| `Plant_1_Generation_Data.csv` | 4,839,076 | `882f75f1c295946633617646cc92343ddb6fb821a2546c82f7e5cc737a13624e` |
| `Plant_1_Weather_Sensor_Data.csv` | 287,847 | `91325041328745c288cb809aebd8b1b59cde54284500902ead1fb393499d6806` |
| `Plant_2_Generation_Data.csv` | 5,805,157 | `9b735e9278774d4d1dd4601047315ef50b3793244d892446f6aabf4fae63bd37` |
| `Plant_2_Weather_Sensor_Data.csv` | 301,443 | `cafd80885a51b88521b3301cffa4e4f013e2516fcb3478b439a81855edac3a64` |

## Generated Processed Files (`data/processed/`)

Executing `notebooks/00_end_to_end_pipeline.ipynb` generates two cleaned, 15-minute-aligned Parquet files (3,264 rows × 15 columns each) under `data/processed/`:

- `data/processed/plant1_clean.parquet`
- `data/processed/plant2_clean.parquet`
