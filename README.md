# Spatiotemporal PM2.5 Forecasting on Uber H3 Grid

3-hour-ahead (`HORIZON = 3`) hourly **PM2.5** air quality forecasting over Benelux and Western Germany (`50.6°–53.4° N, 3.4°–7.4° E`) on a hexagonal **Uber H3** grid (resolution 5, 398 cells), combining 15 months of CAMS Europe air quality data with weather advection features.

## Overview

- **Spatial discretization:** `398` Uber H3 resolution-5 hexagons (~9.9 km edge length, matching the ~0.1° CAMS Europe grid resolution) over `10,944` hours (`4.35M` grid observations, Sep 2024 – Nov 2025).
- **Data sources:** [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api) (`pm2_5`, CAMS Europe) and Open-Meteo Archive API (`wind_speed_10m`, `wind_direction_10m`, `precipitation`). Raw API caches are fetched automatically into `data/` on first run.
- **Leakage-free feature engineering (28 features, all shifted by `t - 3`):**
  - Own temporal lags (`3h, 6h, 12h, 24h, 48h`) and rolling `mean`/`std` (`6h, 24h, 72h`).
  - Isotropic spatial rings (`h3.grid_ring` 1 and 2) and **wind-aligned upwind H3 neighbor averages** capturing aerosol transport.
  - Wind speed, vector wind components `(u, v)`, precipitation, cyclical calendar encodings (`hour`, `day_of_week`, `month`), and Haversine distances to major port/industrial hubs (Rotterdam, Antwerp, Essen).
- **Models:** Naive persistence baseline (`t - 3`), `Ridge`, and residual `LightGBM` (`DeltaRegressor` predicting `y_t - y_{t-3}`).
- **Validation:** Comparison of 4 split strategies — Random, Chronological (full year `2024–2025` -> autumn `2025`), Spatial (held-out Ruhr cluster with a 2-ring H3 buffer), and Spatiotemporal — plus permutation importance and feature ablation.

## Results Summary

### Validation Schemes

| Validation Split | Model | RMSE | MAE | R² |
| :--- | :--- | :---: | :---: | :---: |
| Random (80/20) | Persistence (`t-3`) | `2.749` | `1.782` | `0.866` |
| Random (80/20) | Ridge | `2.260` | `1.513` | `0.910` |
| Random (80/20) | LightGBM | `1.943` | `1.291` | `0.933` |
| Chronological (1 yr -> next autumn) | Persistence (`t-3`) | `2.092` | `1.350` | `0.828` |
| Chronological (1 yr -> next autumn) | Ridge | `1.747` | `1.217` | `0.880` |
| Chronological (1 yr -> next autumn) | LightGBM | `1.559` | `1.040` | `0.905` |
| Spatial (held-out cluster + H3 buffer) | Persistence (`t-3`) | `2.862` | `1.933` | `0.852` |
| Spatial (held-out cluster + H3 buffer) | Ridge | `2.388` | `1.620` | `0.897` |
| Spatial (held-out cluster + H3 buffer) | LightGBM | `2.143` | `1.454` | `0.917` |
| Spatiotemporal (held-out Ruhr, next autumn) | Persistence (`t-3`) | `2.245` | `1.508` | `0.823` |
| Spatiotemporal (held-out Ruhr, next autumn) | Ridge | `1.893` | `1.312` | `0.874` |
| Spatiotemporal (held-out Ruhr, next autumn) | LightGBM | `1.734` | `1.181` | `0.894` |

### Feature Ablation (Chronological Test, LightGBM)

| Feature Set | RMSE | MAE | R² |
| :--- | :---: | :---: | :---: |
| Distances + calendar only | `5.737` | `4.743` | `-0.291` |
| + Own temporal lags | `1.853` | `1.222` | `0.865` |
| + Isotropic H3 neighbor rings | `1.814` | `1.206` | `0.871` |
| Own lags + H3 neighbor rings (no weather) | `1.715` | `1.141` | `0.885` |
| Full set (+ weather & upwind H3 rings) | `1.559` | `1.040` | `0.905` |

## Spatial Maps

![Mean PM2.5 across H3 cells](results/map_target_mean.png)

![LightGBM MAE on chronological test](results/map_error_chrono.png)

## Repository Structure

```text
pm25-h3-forecasting/
├── data/
│   └── map_boundaries.geojson      # Natural Earth coastline/border polygons
├── results/
│   ├── metrics_summary.csv         # Validation metrics across all splits and models
│   ├── lag_contribution.csv        # Feature ablation results
│   ├── map_target_mean.png         # Mean PM2.5 choropleth over H3 grid
│   └── map_error_chrono.png        # LightGBM MAE choropleth (chronological test)
├── pm25_h3_forecasting.ipynb       # Full pipeline with saved outputs and plots
├── requirements.txt
└── README.md
```

## Usage

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook pm25_h3_forecasting.ipynb
```

> Note: Raw hourly `.csv.gz` caches (~46 MB total) are excluded from Git and downloaded automatically from Open-Meteo into `data/` when running the notebook.
