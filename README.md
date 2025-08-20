# BIG-DATA-AND-ANALYSIS-PROJECT-ANIKET-SHETTY
South Australia Road Crashes (2019–2023): Cleaning, Enrichment & Modeling

Link to code: https://github.com/aniketshettyy/BIG-DATA-AND-ANALYSIS-PROJECT-ANIKET-SHETTY

This project ingests SA crash records (2019–2023), repairs/standardizes keys, merges Units & Casualty tables, enriches with historical weather and public holidays, explores geospatial hotspots, and builds daily crash prediction models (classification & regression) plus a short-horizon Prophet forecast.

What’s inside

Data cleaning & key repair: builds a stable REPORT_ID = YYYY-MM-DD_HHMM_SEQ

Merging: joins Crash ↔ Units ↔ Casualty (m:1, then m:m)

Weather backup: downloads hourly/daily weather from Open-Meteo, converts to Adelaide local time

Daily aggregation: unique crash counts, casualties, fatalities

Modeling: Logistic Regression, Random Forest, HistGradientBoosting (with time-series CV), SHAP/PDP interpretation, regression for count prediction, Prophet forecasting

Mapping: Folium interactive choropleth + static PNGs (quantile-binned)

Repository structure (suggested)
.
├─ notebooks/
│  ├─ 01_clean_build_keys.ipynb
│  ├─ 02_merge_full_dataset.ipynb
│  ├─ 03_weather_backup_and_align.ipynb
│  ├─ 04_daily_aggregation_and_eda.ipynb
│  ├─ 05_models_time_series_cv.ipynb
│  ├─ 06_model_interpretation_shap_pdp.ipynb
│  ├─ 07_geospatial_hotspots.ipynb
│  └─ 08_prophet_forecast.ipynb
├─ src/                      # (optional if you split into scripts)
├─ data/
│  ├─ raw/                   # 2019-2023_DATA_SA_{Crash,Units,Casualty}.csv
│  ├─ clean/
│  └─ backup/                # weather downloads
├─ figures/                  # saved plots & static maps
├─ geo/                      # Suburbs_GDA94.geojson
├─ README.md
└─ requirements.txt


If you’re keeping code as scripts instead of notebooks, mirror the names under src/ and call them in order.

Data sources

Crash data: South Australia 2019–2023 crash, units, casualty CSVs (place in data/raw/)

Weather: Open-Meteo Archive API (downloaded automatically by the weather step)

Suburb boundaries: Suburbs_GDA94.geojson (place in geo/)

Quick start
1) Environment
Option A — Conda (recommended on Windows for GeoPandas)
conda create -n sa-crash python=3.10 -y
conda activate sa-crash
# Core scientific stack
pip install -r requirements.txt
# If GeoPandas/pyproj give trouble, use conda-forge for these:
conda install -c conda-forge geopandas pyproj fiona shapely -y
pip install folium contextily

Option B — pip/venv
python -m venv .venv
. .venv/Scripts/activate  # Windows
pip install -r requirements.txt


requirements.txt (place this in your repo)

pandas>=2.0
numpy>=1.23
scikit-learn>=1.3
matplotlib>=3.7
seaborn>=0.12
requests>=2.31
holidays>=0.46
geopandas>=0.14
folium>=0.15
contextily>=1.3
shap>=0.44
prophet>=1.1
cmdstanpy>=1.2
pyproj>=3.6
fiona>=1.9
shapely>=2.0


Notes:

Prophet will download/compile Stan the first time it runs (can take several minutes).

If you see PyArrow issues, force pandas to avoid pyarrow by setting env var PANDAS_USE_PYARROW=0 or installing a compatible pyarrow.

2) Put files in place

Raw CSVs → data/raw/

2019-2023_DATA_SA_Crash.csv

2019-2023_DATA_SA_Units.csv

2019-2023_DATA_SA_Casualty.csv

GeoJSON → geo/Suburbs_GDA94.geojson

Paths in the notebooks/scripts are set to use these folders. If you prefer custom paths, update the path constants at the top of each notebook/script.

How to run (end-to-end)

Run the notebooks in order (or equivalent scripts in src/).

Clean & key repair (01_clean_build_keys):

Builds Year_Month_Day_Time, extracts SEQ, forms NEW_ID, propagates to Units & Casualty.

Outputs:

data/clean/Crash_cleaned.csv

data/clean/Units_cleaned.csv

data/clean/Casualty_cleaned.csv

Merge (02_merge_full_dataset):

Inner-joins Units↔Crash on REPORT_ID, left-joins Casualty on REPORT_ID + Unit No.

Output: data/clean/Full_Crash_Merged_All.csv

Add sequence & order (03_weather_backup_and_align part A + 04_daily_aggregation_and_eda part A):

Add CRASH_DATETIME, CRASH_DATE, daily_seq, sort chronologically.

Output: data/clean/Full_Crash_Merged_All_chronological.csv

Weather backup (03_weather_backup_and_align part B):

Downloads daily/hourly Adelaide weather (Open-Meteo), converts to local time.

Outputs:

data/backup/adelaide_weather_hourly_2019_2023_fixed.csv

data/backup/adelaide_weather_daily_2019_2023.csv

Truncate to weather coverage & aggregate daily (04_daily_aggregation_and_eda):

Keep 2019-01-01 → 2023-09-13; build daily with crash_count, casualties & fatalities; merge weather.

Produces EDA plots and correlation summaries.

Models (TS-aware) (05_models_time_series_cv):

Logistic Regression, Random Forest, HistGradientBoosting (time-series CV).

Compares CV AUC and Test AUC (train < 2022-01-01, test ≥ 2022-01-01).

Optional: refine features; re-fit GBM.

Interpretability (06_model_interpretation_shap_pdp):

SHAP summary, Partial Dependence for key features.

Regression (counts) (06_model_interpretation_shap_pdp end / separate cell):

HistGradientBoostingRegressor on crash_count (reports MAE & R²).

Holidays (04 or 05, “Adding SA Public Holidays”):

Adds is_holiday + simple school holiday flags; retrain/evaluate.

Geospatial hotspots (07_geospatial_hotspots):

Aggregates crashes by Suburb, merges with GeoJSON, writes:

Interactive map: crash_hotspots.html

Static PNG(s): figures/fig_crash_hotspots.png (and optional basemap)

Forecasting (08_prophet_forecast):

Prophet forecast for next 90 days; plots forecast and components.

Results (expected checkpoints)

Cleaned & merged CSVs in data/clean/

Daily table (daily) with weather/holiday features (in memory or exported from notebook)

Model comparison table (LogReg / RF / GBM) with CV/Test AUC (≈0.68–0.73 CV AUC; ≈0.71–0.75 Test AUC in the shared run)

Interpretation plots: confusion matrices, PR curves, SHAP summary, PDPs

Maps: crash_hotspots.html, figures/fig_crash_hotspots.png

Prophet forecast figure(s)

Troubleshooting

GeoPandas/pyproj on Windows: prefer conda install -c conda-forge geopandas pyproj fiona shapely.

Permutation importance on Windows: use n_jobs=1 for permutation_importance to avoid pickling errors.

PyArrow warnings: set PANDAS_USE_PYARROW=0 if needed.

Prophet: first run can be slow (Stan build); ensure cmdstanpy installs correctly and you have build tools.
