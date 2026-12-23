<div align="center">

# Solar-PV-Audit-XAI

**Operational Photovoltaic Data Auditing, Robust Target Design, 60-Minute Forecasting, and TreeSHAP Physical Attribution**

![Python 3.13.9](https://img.shields.io/badge/Python-3.13.9-3776AB?style=flat-square)
![Notebook](https://img.shields.io/badge/Pipeline-End--to--End_Notebook-F37626?style=flat-square)
![Status](https://img.shields.io/badge/Status-Independent_Research_Project-475569?style=flat-square)
![Reproducibility](https://img.shields.io/badge/Reproducibility-Validated_on_Windows-16A34A?style=flat-square)

</div>

---

**Research Title:** *Operational Photovoltaic Data Auditing and Robust Parametric Target Design: Implications for 60-Minute Forecasting and TreeSHAP Physical Attribution*  
**Author:** Farhad Shafiee — Department of Computer Engineering, Ma.C., Islamic Azad University, Mashhad, Iran  
**Project Status:** Independent Research Project (Code & Experimental Artifacts; Not Peer-Reviewed)

---

## Table of Contents

- [Overview](#overview)
- [Principal Contributions](#principal-contributions)
- [Key Experimental Results](#key-experimental-results)
- [Research Workflow](#research-workflow)
- [Original Research Figures](#original-research-figures)
- [Quick Start](#quick-start)
- [Repository Structure](#repository-structure)
- [Dataset Availability & Limitations](#dataset-availability--limitations)
- [Licensing & Citation](#licensing--citation)

---

## Overview

Utility-scale photovoltaic (PV) telemetry frequently exhibits partial-fleet inverter dropouts and unlogged underproduction episodes that distort physical performance diagnostics and downstream forecasting models. Using a 34-day, 15-minute-resolution operational benchmark covering two utility-scale PV plants (**44 inverters total**: Plant 1 with 93.66% complete-fleet coverage and low outage-flag incidence vs. Plant 2 with 72.15% complete-fleet coverage and frequent outage and curtailment-like anomalies), this independent research project investigates how data-hygiene and target-design choices govern:

1. **Parametric thermal auditing** using apparent effective thermal coefficients ($\gamma$),
2. **Leakage-free 60-minute ($h = 4$) operational forecasting** for fleet-mean power (`AC_MEAN`), and
3. **Post-hoc TreeSHAP physical attribution** evaluated against field telemetry and synthetic positive controls.

---

## Principal Contributions

1. **Forensic PV Telemetry Auditing and Robust Diagnostic Target Design:** Separates `AC_MEDIAN` as a cross-sectional **diagnostic auditing reference** paired with a train-calibrated, exploratory **curtailment-like** flag from `AC_MEAN` as the **operational forecasting target**, mitigating telemetry-anomaly thermal distortion without the hot-midday sample-selection bias of aggressive inverter-level screening.
2. **Leakage-Free 60-Minute Operational Forecasting and Screening Tradeoffs:** Evaluates an `F0`–`F3` feature ladder under strict chronological splitting (Days 1–24 train, Days 25–34 held-out test) and shows that the `F2` feature bundle drives the primary forecasting skill gain, whereas aggressive full-screened row deletion degrades operational `AC_MEAN` forecasting on Raw Test under train/test distribution mismatch.
3. **TreeSHAP Physical Attribution Auditing with Synthetic Positive Controls:** Reports an unconfirmed a priori physical-attribution hypothesis on field telemetry alongside an idealized synthetic positive control, showing attenuated thermal encoding in Nowcast-F0 tree ensembles and cautioning against standalone XAI physical validation.

---

## Key Experimental Results

| Domain | Key Finding | Evidence |
| :--- | :--- | :--- |
| **Telemetry Coverage** | Complete-fleet (n = 22) coverage is **93.66%** (Plant 1; 2.9% high-irradiance G > 0.40 kW/m² outage flags) vs. **72.15%** (Plant 2; 60.4% outage flags and 4.12% curtailment-like flags) across 34 days. | [`table1a_forensic_audit.csv`](results/tables/table1a_forensic_audit.csv) |
| **Apparent Thermal Audit** | On Plant 2 (G > 0.40 kW/m²), raw `AC_MEAN` yields apparent γ = **−1.309 %/°C** (R² = **−0.1223**); pairing `AC_MEDIAN` with curtailment-like screening yields γ = **−0.557 %/°C** (R² = **0.8004**). Paired daily block bootstrap confirms significant shifts from Plant 2 raw `AC_MEAN` to both `AC_MEDIAN` variants (p < 0.001; mean differences **−0.839 %/°C** and **−0.754 %/°C**). | [`table1b_physics_gamma_strategies.csv`](results/tables/table1b_physics_gamma_strategies.csv), [`results_manifest.json`](results/results_manifest.json) |
| **Screening Selection Bias** | Aggressive inverter-level screening on Plant 2 removes 60.4% of high-irradiance (G > 0.40 kW/m²) intervals and reduces `AC_MEDIAN` fit to R² = **0.1255** (empirical p < 0.001 vs. size-matched random subsets). | [`results_manifest.json`](results/results_manifest.json) |
| **60-Min Feature Ablation** | On Plant 1, the `F2` feature bundle yields **28.130%** nRMSE (**+16.048%** skill over Smart Persistence) with Ridge; on Plant 2 (`Raw→Raw`), Ridge `F3` reaches **+18.046%** skill. | [`table2a_feature_ablation_60min.csv`](results/tables/table2a_feature_ablation_60min.csv) |
| **Screening vs. Operational Forecast** | On Plant 2 Raw Test (n = 453), training LightGBM `F3` on Full-Screened data (n = 297) degrades nRMSE from **37.124%** to **43.546%** and loses demonstrable skill over Smart Persistence (HLN-DM p = **0.5574**; non-significance does not imply statistical equivalence). | [`table2b_plant2_3x2_matrix.csv`](results/tables/table2b_plant2_3x2_matrix.csv) |
| **TreeSHAP & Synthetic Control** | On Plant 1 Nowcast-F0 (R² = **0.9452**), combined interventional thermal TreeSHAP slope is **−0.042 %/°C**. The synthetic positive control exhibits a **+0.156 %/°C** zero-slope bias (γ_true = 0.0 %/°C) and a **1.059** recovery slope. | [`table3a_treeshap_physics_audit.csv`](results/tables/table3a_treeshap_physics_audit.csv), [`table3c_synthetic_positive_control.csv`](results/tables/table3c_synthetic_positive_control.csv) |

---

## Research Workflow

![End-to-end research pipeline from raw PV telemetry through forensic auditing into thermal analysis, 60-minute forecasting, TreeSHAP physical attribution, and reproducible artifacts](docs/workflow.svg)

---

## Original Research Figures

Historical figure labels such as 'Healthy Control' and 'Fault-Prone' describe observed telemetry regimes rather than independently verified equipment health or fault diagnoses.

### Figure 1 — Forensic Telemetry Auditing & Fleet Coverage
![Four-panel operational data diagnostics comparing Plant 1 and Plant 2 irradiance-power scatter with outage and curtailment-like flags, hourly fault concentration, and daily complete-fleet coverage](results/figures/fig1_forensic_eda.png)
*Figure 1 ([PDF](results/figures/fig1_forensic_eda.pdf)): Operational data diagnostics: (a–b) irradiance vs. mean AC power with inverter-outage and curtailment-like flags, (c) hourly fault concentration (G > 0.30 kW/m²), and (d) daily complete-fleet coverage across the 34-day span.*

### Figure 2 — 60-Minute Forecast Ablation & Training-Regime Matrix
![Two-panel forecasting figure showing F0 to F3 feature ablation nRMSE against Smart Persistence on the left and the Plant 2 3x2 training-evaluation regime matrix for LightGBM F3 on the right](results/figures/fig2_ablation_and_matrix.png)
*Figure 2 ([PDF](results/figures/fig2_ablation_and_matrix.pdf)): Leakage-free 60-minute (h = 4) operational forecasting: (a) F0–F3 feature ablation vs. Smart Persistence, and (b) Plant 2 3×2 training/evaluation regime matrix for LightGBM F3.*

### Figure 3 — TreeSHAP Physical Attribution Audit (Nowcast-F0)
![Four-panel TreeSHAP thermal audit showing normalized thermal SHAP versus module temperature, estimated apparent gamma SHAP with 95 percent day-block confidence intervals, and pairwise irradiance-temperature interactions](results/figures/fig3_treeshap_physics_audit.png)
*Figure 3 ([PDF](results/figures/fig3_treeshap_physics_audit.pdf)): TreeSHAP thermal audit on Nowcast-F0 (G > 0.40 kW/m²): (a–b) interventional thermal attribution and γ̂_SHAP with 95% day-block CIs, and (c–d) supplementary tree_path_dependent pairwise interaction 2Φ(G, Tₘ).*

### Figure 4 — Synthetic Positive Control vs. Real Field Attribution
![Plot comparing recovered thermal SHAP slopes on synthetic positive controls at true gamma 0.0, -0.4, and -0.8 percent per degree Celsius against the ideal 1-to-1 line and real Plant 1 field attribution](results/figures/fig4_synthetic_positive_control.png)
*Figure 4 ([PDF](results/figures/fig4_synthetic_positive_control.pdf)): Synthetic positive control on real Plant 1 features (G, Tₘ, Tₐ) across γ_true ∈ {0.0, −0.4, −0.8} %/°C compared against real Plant 1 field attribution.*

---

## Quick Start

1. **Install dependencies** (Python `3.13.9`):
   ```bash
   pip install -r requirements-dev.txt
   ```
2. **Acquire and place raw datasets:** Follow [`data/README.md`](data/README.md) to download the four source CSVs and place them under `data/raw/`.
3. **Run in a separate working copy** (execution overwrites `data/processed/` and `results/` in place):
   ```bash
   jupyter lab notebooks/00_end_to_end_pipeline.ipynb
   ```
   Execute all 8 code cells sequentially (`1` through `8`). See [`docs/reproducibility.md`](docs/reproducibility.md) for headless execution (`SOLAR_PV_PROJECT_ROOT`) and isolated validation details.

---

## Repository Structure

```text
Solar-PV-Audit-XAI/
├── README.md                          # Project overview, verified results, and figures
├── LICENSE                            # MIT License (author's original software code)
├── CITATION.cff                       # Citation metadata (CFF 1.2.0)
├── .gitignore                         # Excludes raw/processed datasets, manuscripts, caches, and environment files
├── requirements.txt                   # Pinned runtime package versions (Python 3.13.9)
├── requirements-dev.txt               # Runtime + Jupyter execution tooling
├── data/
│   └── README.md                      # External Kaggle source, CSV checksums, placement guide
├── docs/
│   ├── artifact_integrity.json        # SHA-256 & sizes of historical publication artifacts
│   ├── reproducibility.md             # Execution guide & isolated validation summary
│   └── workflow.svg                   # Pipeline architecture diagram
├── notebooks/
│   └── 00_end_to_end_pipeline.ipynb   # Consolidated 8-stage reproducible research notebook
└── results/
    ├── figures/                       # 4 research figures (PNG & PDF)
    ├── tables/                        # 9 CSV result tables (table1a–table3d)
    ├── requirements.txt               # Package versions exported by the notebook
    └── results_manifest.json          # Seed, environment, artifact paths, and summary metrics
```

---

## Dataset Availability & Limitations

- **Datasets Not Distributed:** Raw and processed datasets (`data/raw/`, `data/processed/`) are excluded from this repository because dataset redistribution permission remains unverified. Users must obtain the raw CSV files directly from the original source documented in [`data/README.md`](data/README.md).
- **Scientific Scope & Limitations:** Observed findings derive from a single two-plant benchmark over a 34-day span (10-day held-out test set) and should not be generalized unconditionally across climates, module technologies, or unseen plants without external validation; `AC_MEDIAN` and curtailment-like flags were designed exploratorily without inverter status logs; multiple-testing adjustments affect borderline p-values; and the synthetic positive control uses i.i.d. Gaussian residual noise rather than autocorrelated, heteroscedastic field residuals.
- **Reproducibility Scope:** End-to-end execution was validated on Windows in an existing Conda `base` environment (`Python 3.13.9`); clean-environment installation and cross-platform execution remain unverified.

---

## Licensing & Citation

- **Software Code License:** The author's original software code in this repository is licensed under the [MIT License](LICENSE) (`Copyright (c) 2026 Farhad Shafiee`).
- **Third-Party Datasets & Dependencies:** Third-party datasets are **not** included in or relicensed by this repository. Third-party Python dependencies retain their respective upstream licenses.
- **Research Figures, Tables & Documentation:** Generated figures, tables, and documentation in `results/`, `docs/`, `README.md`, and `data/README.md` are shared for academic portfolio and reproducibility inspection; no separate license is assigned to these non-code materials beyond repository viewing unless explicitly specified by the author.
- **Manuscript:** The full manuscript is maintained privately outside this repository.
- **Citation:** See [`CITATION.cff`](CITATION.cff) for software citation metadata.
