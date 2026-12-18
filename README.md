# Forecast-Dependent Carbon Savings for Flexible AI Batch Jobs (Form EIA-930, 2025)

Reproducible Python pipeline and output artifacts evaluating how much of an ideal oracle's generation-based CO₂ savings survive realistic forecasting when comparing **24-hour persistence** against a **lightweight gradient-boosted model (`HistGradientBoostingRegressor`)** across three contrasting U.S. Form EIA-930 balancing authorities in 2025.

## Study Design
- **Training & Grid Screening Year:** 2024 Form EIA-930 hourly data (61 Lower-48 balancing authorities screened strictly on 2024 shares, completeness ≥ 98%, net imports ≤ 20%, absolute two-way interchange ≤ 20%, mean load ≥ 1,000 MW).
- **Selected Grid Archetypes:**
  - **CISO** (Solar-heavy: 22.49% solar in 2024; 99.35% clean hours in 2024 & 2025)
  - **SWPP** (Wind-heavy: 37.61% wind in 2024; 99.91%–99.92% clean hours)
  - **LGEE** (Fossil-heavy: 99.01% fossil in 2024; 99.86%–99.93% clean hours)
- **Workload & Evaluation:** Simulated 4-hour non-preemptible constant-load (1 MW) batch jobs under **12-hour** and **24-hour** deadlines across paired observed-only 2025 UTC windows (N = 8,308 to 8,706 windows per setting), with weekly block-bootstrapped 95% confidence intervals (1,000 resamples, seed = 42).
- **Leakage Controls:** Automated future-perturbation causality checks passed (`max_diff = 0.0`) on all three grids; hyperparameters tuned strictly via 3 forward-chaining 2024 seasonal validation folds.

## Summary of 2025 Results (% of Ideal Oracle Savings Retained)

| Grid | Deadline | Oracle Reduction | 24h Persistence (95% CI) | 7-Day Naive | Lightweight ML (95% CI) | ML − 24h Persistence (95% CI) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **CISO** (Solar) | 12h | 15.75% | 87.58% (84.69, 90.30) | 80.02% | 89.70% (87.66, 91.54) | +2.12 pp (+0.65, +3.92) |
| **CISO** (Solar) | 24h | 24.87% | 83.17% (79.48, 86.56) | 75.13% | 86.09% (83.24, 88.78) | +2.92 pp (+0.94, +5.08) |
| **SWPP** (Wind) | 12h | 9.85% | 30.21% (19.99, 39.82) | 27.43% | 64.59% (59.71, 69.18) | +34.38 pp (+27.47, +41.11) |
| **SWPP** (Wind) | 24h | 18.49% | 19.74% (8.17, 30.65) | 25.17% | 57.93% (51.82, 63.48) | +38.19 pp (+29.72, +46.48) |
| **LGEE** (Fossil) | 12h | 1.37% | 48.57% (41.65, 54.80) | 25.85% | 48.12% (42.37, 53.52) | -0.44 pp (-5.27, +4.36) |
| **LGEE** (Fossil) | 24h | 2.40% | 44.03% (35.94, 51.95) | 24.53% | 42.55% (35.27, 49.24) | -1.48 pp (-7.53, +4.23) |

## Reproducing the Pipeline
1. Install dependencies (Python 3.10+):
   ```bash
   pip install pandas numpy scikit-learn matplotlib openpyxl
2. Open and run `eia930.ipynb` sequentially in Google Colab or Jupyter.
3. Cell 1 downloads the four official 6-month bulk CSV files directly from the U.S. EIA (`[https://www.eia.gov/electricity/gridmonitor/sixMonthFiles/](https://www.eia.gov/electricity/gridmonitor/sixMonthFiles/)`) into `data_raw/` and logs SHA-256 checksums in `outputs/phase1_manifest.json`. Raw bulk CSVs (~177 MB) are excluded from this repository to keep the repo lightweight.

## Data Sources & Emission Factors
- **Hourly Grid Telemetry:** U.S. Energy Information Administration, Form EIA-930 Six-Month Balance Files (`2024_Jan_Jun`, `2024_Jul_Dec`, `2025_Jan_Jun`, `2025_Jul_Dec`).
- **Fuel Emission Factors:** U.S. EIA FAQ 74 (2023 U.S. utility-scale averages, updated Dec 11, 2024: Coal 2.31, Natural Gas 0.96, Petroleum 2.46 lbs CO₂/kWh; zero direct operational CO₂ for nuclear, hydro, solar, wind, and geothermal).

## Claim Boundary
Results measure generation-based average CO₂ intensity without cross-border import attribution, plant-specific marginal dispatch modeling, or external weather forecasts.

## License
MIT License — see `LICENSE`.
