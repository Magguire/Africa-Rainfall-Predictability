# Africa Rainfall Predictability

> **Finding the most predictable rainfall region in Africa using a causal, cross-validated multi-driver regression approach.**

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)
[![GitHub](https://img.shields.io/badge/GitHub-Repo-black?logo=github)](https://github.com/Magguire/Africa-Rainfall-Predictability)

---

## Overview

This project identifies **where in Africa inter-annual wet-season rainfall is most predictable** from large-scale ocean-atmosphere climate drivers known *before* the season begins, producing skill that is actionable for seasonal forecasting.

---


### SST Predictors

Six de-collinearised indices are used in joint regression:

| Index | Region | Notes |
|---|---|---|
| **Niño3.4** | Central equatorial Pacific | Core ENSO indicator |
| **DMI** | Indian Ocean Dipole (west − east) | Constructed as dipole to avoid collinearity |
| **SIOD** | Subtropical Indian Ocean Dipole | SW Indian Ocean influence on southern Africa |
| **TAG** | Tropical Atlantic Gradient (TNA − TSA) | Atlantic cross-equatorial SST contrast |
| **Atl3** | Equatorial Atlantic | Atlantic Niño |
| **Benguela** | SE Atlantic upwelling zone | Benguela Niño/Niña |

---

## Project Structure

```
Africa-Rainfall-Predictability/
├── search_region.ipynb       # Main analysis notebook
├── data/
│   ├── noaaoisst.mon.mean.nc # NOAA OI SST (monthly)
│   └── cmapprecip.mon.mean.nc# CMAP precipitation (monthly)
├── assets/                   # All figures and CSV output
│   ├── map_wet_seasons.png
│   ├── map_predictability.png
│   ├── map_dominant_driver.png
│   ├── top_pixel_skill.png
│   ├── top_pixel_attribution.png
│   ├── field_significance_null.png
│   ├── sst_indices_timeseries.png
│   ├── sst_indices_corr.png
│   ├── wet_season_validation.png
│   ├── summary_dashboard.png
│   └── skill_results.csv
├── requirements.txt
└── README.md
```

---

## Getting Started

### Prerequisites

- Python 3.8 or higher
- The two NetCDF data files (see [Data Sources](#-data-sources) below)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Magguire/Africa-Rainfall-Predictability.git
cd Africa-Rainfall-Predictability

# 2. (Recommended) Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # Linux/macOS
# venv\Scripts\activate         # Windows

# 3. Install dependencies
pip install -r requirements.txt
```

### Running the Notebook

```bash
jupyter notebook search_region.ipynb
```

Or on Google Colab — uncomment the `!pip install` cell at the top of the notebook before running.

> **Tip:** The Monte Carlo permutation step (Section 8) is the slowest part. With the default `N_PERMUTATIONS = 200` it can take 20–60 minutes depending on your hardware. Set it to `50` for a quick test run.

---

## Dependencies

```txt
numpy
pandas
xarray
netCDF4
scipy
scikit-learn
matplotlib
cartopy
```

Install all at once:

```bash
pip install -r requirements.txt
```

---

## 🌐 Data Sources

This project requires two publicly available monthly gridded datasets. Download and place them in the `data/` directory.

| Dataset | Variable | Source | File |
|---|---|---|---|
| **NOAA OI SST v2** | Sea surface temperature | [NOAA PSL](https://psl.noaa.gov/data/gridded/data.noaa.oisst.v2.html) | `noaaoisst.mon.mean.nc` |
| **CMAP Precipitation** | Precipitation | [NOAA PSL](https://psl.noaa.gov/data/gridded/data.cmap.html) | `cmapprecip.mon.mean.nc` |

Both datasets are free and publicly accessible. The analysis uses their common overlapping period automatically.

---

## Configuration

Key parameters are centralised in **Section 2** of the notebook and can be tuned without touching the analysis code:

| Parameter | Default | Effect |
|---|---|---|
| `SPATIAL_RESOLUTION` | `2.5°` | Grid resolution — coarser is faster |
| `WET_SEASON_WINDOW` | `3 months` | Width of the wet-season detection window |
| `DETECT_BIMODAL` | `True` | Detect secondary wet season (e.g., Kenya) |
| `PRESEASON_LAG_MONTHS` | `1` | Gap between end of predictor window and season onset |
| `PREDICTOR_WINDOW` | `3 months` | Averaging window for SST indices |
| `MIN_YEARS` | `25` | Minimum years of data required per pixel |
| `N_PERMUTATIONS` | `200` | Monte Carlo iterations for field significance |
| `MIN_DAILY_RAINFALL` | `0.5 mm/day` | Aridity mask (~180 mm/yr annual mean) |

---


## Limitations

- Analysis uses ~40 years of monthly data; with ~40 effective degrees of freedom, ranking *within* the significant cluster should not be over-interpreted.
- Only six SST indices are included; drivers such as the AMO, MJO, or soil moisture could shift results.
- All results are linear; non-linear teleconnections are not captured.
- Despite LOOCV, residual optimism from wet-season detection (which uses the full time series) is possible.

---

## License

This project is licensed under the [MIT License](LICENSE).

---

## Acknowledgements

- NOAA Physical Sciences Laboratory for OISST and CMAP datasets
- The broader climate science community for the conceptual framework of seasonal predictability and SST teleconnections over Africa
