# Flood Susceptibility Mapping — West Rapti River Basin, Nepal

**Machine-learning-based flood susceptibility assessment using multi-sourced geospatial data**

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue.svg)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange.svg)](https://scikit-learn.org/)
[![XGBoost](https://img.shields.io/badge/XGBoost-Gradient%20Boosting-green.svg)](https://xgboost.readthedocs.io/)
[![Google Earth Engine](https://img.shields.io/badge/Google%20Earth%20Engine-Geospatial-4285F4.svg)](https://earthengine.google.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

This repository contains the code for the study:

> **Shrestha, D., & Shrestha, R. (2026).** *Machine Learning Based Flood Susceptibility Assessment in the West Rapti River Basin Using Multi Sourced Geospatial Data.* Journal of Land Management and Geomatics Education, Volume VIII, pp. 18–24.

Three machine-learning models — **Random Forest (RF)**, **Extreme Gradient Boosting (XGBoost)** and an **Artificial Neural Network (ANN)** — are trained on flood inventory points derived from Sentinel-1 SAR imagery and nine flood-conditioning factors to map flood-prone areas in the West Rapti River Basin (WRRB).

## Study Area

The **West Rapti River Basin** lies in mid-western Nepal and is a tributary system of the Karnali (Ghaghara) River.

- **Area:** ~6,971 km²
- **Extent:** 27°40′35″ N – 28°34′21″ N, 81°39′23″ E – 83°09′39″ E
- **Elevation:** 125 m – 3,665 m
- **Mean annual rainfall:** ~1,587 mm (≈ 80% during the June–September monsoon)
- **Main tributaries:** Arun Khola, Jhimruk Khola, Dundhuwa River, Mari Khola, Lungri Khola

---

## Methodology

```
 Sentinel-1 SAR (pre/post flood: 2017, 2019, 2024)
            │  SNAP preprocessing: orbit file, subset, thermal noise removal,
            │  calibration, speckle filtering, terrain correction, band maths
            ▼
 Flood inventory ── 280 flooded (1) + 280 non-flooded (0) points
            │       (2,500 m buffer between classes)
            ▼
 Extract 9 conditioning factors at each point (GEE + QGIS)
            ▼
 Cleaning (null removal, IQR capping) → Multicollinearity check (PCC, VIF)
            ▼
 80 / 20 train–test split → GridSearchCV tuning → 10-fold cross-validation
            ▼
   ┌──────────────┬──────────────┬──────────────┐
   │ Random Forest│   XGBoost    │     ANN      │
   └──────────────┴──────────────┴──────────────┘
            ▼
 Accuracy · Recall · F1-score · AUC-ROC
            ▼
 Susceptibility maps (5 classes, Jenks natural breaks)
```

### Flood-conditioning factors

| # | Factor | Source |
|---|--------|--------|
| 1 | Aspect | SRTM DEM (30 m) |
| 2 | Curvature | SRTM DEM (30 m) |
| 3 | Terrain Ruggedness Index (TRI) | SRTM DEM (30 m) |
| 4 | Distance from river | National Geoportal of Nepal |
| 5 | Rainfall | CHIRPS (5 km) |
| 6 | Soil moisture | SMAP (9 km) |
| 7 | Soil texture | FAO/UNESCO |
| 8 | NDVI | Landsat 8 (30 m) |
| 9 | Land use / land cover (LULC) | Esri / Sentinel-2 (10 m) |

All PCC values were below 0.6 and all VIF values below 5, so no factor was dropped for multicollinearity.

### Data sources

| Dataset | Source |
|---------|--------|
| SRTM DEM (30 m) | USGS |
| Soil / soil moisture | FAO/UNESCO, SMAP |
| Land use (10 m) | Esri / Sentinel-2 |
| Rainfall (5 km) | CHIRPS |
| NDVI (30 m) | Landsat 8 |
| Historic flood points | Copernicus Sentinel-1 |
| Nepal boundary / river network | National Geoportal of Nepal |
| River basin boundary | HydroSHEDS |



## Model Configuration

Hyperparameters were selected with `GridSearchCV`:

| Model | Optimal parameters |
|-------|--------------------|
| **Random Forest** | `n_estimators=128`, `max_depth=16`, `max_features='sqrt'`, `min_samples_split=2`, `bootstrap=True` |
| **XGBoost** | `n_estimators=150`, `max_depth=4`, `learning_rate=0.08`, `gamma=0.1`, `subsample=0.85` |
| **ANN (MLP)** | `hidden_layer_sizes=(128,)`, `activation='relu'`, `batch_size=64`, `learning_rate_init=0.005`, `solver='adam'` |

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/Flood-Susceptibility-Mapping.git
cd Flood-Susceptibility-Mapping
```

### 2. Create an environment and install dependencies

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Main libraries: `numpy`, `pandas`, `scikit-learn`, `xgboost`, `matplotlib`, `seaborn`, `rasterio`, `geopandas`, `statsmodels` (for VIF).

### 3. Run the workflow

Run the notebooks in order (`01` → `04`), or adapt the paths in each to your own data.

### Tools used outside Python

- **ESA SNAP** — Sentinel-1 SAR preprocessing
- **QGIS** — flood extent digitisation, factor preparation, map layouts
- **Google Earth Engine** — extracting factor values at sample points
- **Google Earth Pro** — visual checking of flooded / non-flooded samples

---

## Limitations

- Only three historical flood events (2017, 2019, 2024) were available for the inventory.
- Some inputs are coarse (rainfall at 5 km, soil moisture at 9 km), which limits fine-scale accuracy.
- Tree-based ensembles may still overfit despite 10-fold cross-validation and tuning; more field data and longer hydro-meteorological records would help.

---

## Citation

If you use this code or data, please cite:

```bibtex
@article{shrestha2026flood,
  title   = {Machine Learning Based Flood Susceptibility Assessment in the West Rapti River Basin Using Multi Sourced Geospatial Data},
  author  = {Shrestha, Dibikshya and Shrestha, Rabi},
  journal = {Journal of Land Management and Geomatics Education},
  volume  = {VIII},
  pages   = {18--24},
  year    = {2026}
}
```

---

## Authors

- **Dibikshya Shrestha** — GIS Engineer, Kathmandu Metropolitan City · jbdibikshyashrestha@gmail.com
- **Rabi Shrestha** — NEA Engineering Company Ltd. · rabi.shrestha@neaec.com.np

---



This project is released under the MIT License — see [LICENSE](LICENSE) for details.

## 🙏 Acknowledgements

Data provided by USGS, ESA Copernicus, CHIRPS, NASA SMAP, FAO/UNESCO, Esri, HydroSHEDS and the National Geoportal of Nepal.
