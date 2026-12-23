# Reproducibility Guide

This document describes how to reproduce the experimental pipeline in `notebooks/00_end_to_end_pipeline.ipynb` and summarizes the isolated reproducibility validation performed prior to repository publication.

---

## 1. Environment Requirements

- **Validated Python version:** `3.13.9`
- **Runtime dependencies:** [`requirements.txt`](../requirements.txt)
  - `numpy==2.1.3`, `pandas==2.2.3`, `scipy==1.15.2`, `scikit-learn==1.6.1`, `lightgbm==4.6.0`, `shap==0.52.0`, `matplotlib==3.10.1`, `pyarrow==21.0.0`, `ipython==9.7.0`
- **Notebook execution dependencies:** [`requirements-dev.txt`](../requirements-dev.txt)
  - Includes `-r requirements.txt` plus `jupyterlab==4.4.7`, `ipykernel==6.31.0`, `nbformat==5.10.4`, `nbconvert==7.16.6`

Install dependencies in a Python 3.13 environment:

```bash
pip install -r requirements-dev.txt
```

> **Note:** Clean-environment installation from scratch and cross-platform execution (Linux/macOS) have **not** been tested. Validation was performed on Windows using the existing Python `3.13.9` Conda `base` environment.

---

## 2. Dataset Prerequisites

Raw and processed datasets are **not distributed** in this repository because dataset redistribution permission remains unverified.

1. Download the dataset from Kaggle: [Solar Power Generation Data](https://www.kaggle.com/datasets/anikannal/solar-power-generation-data).
2. Place the four CSV files under `data/raw/` and verify their filenames and SHA-256 checksums against [`data/README.md`](../data/README.md):
   - `data/raw/Plant_1_Generation_Data.csv`
   - `data/raw/Plant_1_Weather_Sensor_Data.csv`
   - `data/raw/Plant_2_Generation_Data.csv`
   - `data/raw/Plant_2_Weather_Sensor_Data.csv`

---

## 3. Running the Pipeline

> **Important:** Executing `notebooks/00_end_to_end_pipeline.ipynb` **overwrites existing generated outputs** in `data/processed/` and `results/` in place. Run the pipeline in a **separate working copy** of the repository if you wish to preserve the checked-in historical artifacts untouched.

### Option A: Interactive Jupyter Execution

1. Launch JupyterLab from the repository root (or set `SOLAR_PV_PROJECT_ROOT` to the repository root path):
   ```bash
   jupyter lab notebooks/00_end_to_end_pipeline.ipynb
   ```
2. Run all **8 code cells sequentially** (`1` through `8`) from top to bottom. Cells 2–8 depend on in-memory objects created by earlier cells.

### Option B: Headless Execution via `nbconvert`

```bash
export SOLAR_PV_PROJECT_ROOT="/path/to/working-copy"
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=600 notebooks/00_end_to_end_pipeline.ipynb
```

On Windows PowerShell, set `$env:SOLAR_PV_PROJECT_ROOT = "<path-to-working-copy>"`. If `SOLAR_PV_PROJECT_ROOT` is unset, Cell 0 searches the current working directory and its parent directories for `data/raw/`.

---

## 4. Expected Outputs (21 Files)

- **Processed datasets (`data/processed/`):**
  - `plant1_clean.parquet`, `plant2_clean.parquet`
- **CSV result tables (`results/tables/`):**
  - `table1a_forensic_audit.csv`, `table1b_physics_gamma_strategies.csv`, `table1c_gamma_threshold_sensitivity.csv`
  - `table2a_feature_ablation_60min.csv`, `table2b_plant2_3x2_matrix.csv`
  - `table3a_treeshap_physics_audit.csv`, `table3b_treeshap_irradiance_bands.csv`, `table3c_synthetic_positive_control.csv`, `table3d_secondary_checks.csv`
- **Figures (`results/figures/`):**
  - `fig1_forensic_eda.{png,pdf}`, `fig2_ablation_and_matrix.{png,pdf}`, `fig3_treeshap_physics_audit.{png,pdf}`, `fig4_synthetic_positive_control.{png,pdf}`
- **Reproducibility records (`results/`):**
  - `results/results_manifest.json`, `results/requirements.txt`

> **Note on `docs/artifact_integrity.json`:** [`docs/artifact_integrity.json`](artifact_integrity.json) records the SHA-256 checksums and byte sizes of the historical publication artifacts packaged in this repository. Future re-executions may produce different PDF `/CreationDate` metadata or minor figure-rendering variations even when numerical outputs match identically.

---

## 5. Isolated End-to-End Validation Summary

Prior to publication preparation, the pipeline was executed end-to-end in an isolated working copy containing only the notebook, dependency files, and verified raw CSVs (`SOLAR_PV_PROJECT_ROOT` explicitly set):

| Check | Outcome |
| :--- | :--- |
| Environment | Windows, existing Conda `base` (`Python 3.13.9`), pinned 9 runtime packages |
| Observed runtime | `73.93` seconds (`SEED = 42`, fresh kernel) |
| Notebook execution | **8/8** code cells executed sequentially with `0` errors |
| Generated artifacts | **21/21** expected files generated |
| Processed Parquet comparison | **2/2** byte-identical SHA-256 (`max_abs_diff = 0.000e+00`) |
| CSV result tables comparison | **9/9** byte-identical SHA-256 (`max_abs = 0.000e+00`) |
| Headline metric checks | **14/14** reproduced identically |
| PNG figure comparison | **3/4** byte-identical (`fig1`, `fig3`, `fig4`); `fig2` shows minor layout/legend rendering differences with identical underlying CSV values |
| PDF figure comparison | **4/4** structurally valid; expected `/CreationDate` metadata differences (plus minor layout rendering difference on `fig2`) |
| Manifest & requirements | `results_manifest.json` and `results/requirements.txt` identical to historical baselines |
| Confirmed scientific mismatches | **0** |

### Known Limitations
- Validation reflects execution in the existing Windows Conda `base` environment rather than a freshly created virtual environment or Linux/macOS host.
- An unrelated pre-existing conflict in the host Conda environment (`s3fs 2025.10.0` vs. `fsspec 2026.7.0`) did not affect any pipeline dependency.
