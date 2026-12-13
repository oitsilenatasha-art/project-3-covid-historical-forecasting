# Project 3: COVID-19 Historical Progression & Time-Series Forecasting

A reproducible time-series analysis and forecasting exercise on archived global COVID-19 case data.

## ⚠️ Historical Framing

Johns Hopkins University (JHU) CSSE **stopped reporting these global series in March 2023**, and its GitHub repository is archived. This is a **retrospective historical forecasting exercise** using a defined date range (2020-01-22 → 2023-03-09). Outputs from this project **must not** be described as a live 2026 pandemic forecast.

## Project Overview

This project builds a transparent short-horizon forecasting pipeline for global daily COVID-19 cases. It includes:

- Data ingestion, reshaping, and validation (wide → tidy)
- Derived daily incident cases and 7-day rolling means / standard deviations
- **9 exploratory and diagnostic figures**
- Chronological train/test split (no shuffling)
- A Naive baseline benchmark
- Augmented Dickey-Fuller (ADF) stationarity test
- ARIMA(1,1,1) model with 95% confidence intervals
- MAE / RMSE evaluation of both models
- A 3–4 page technical brief (PDF)

## Data Source & Provenance

- **Source:** [Johns Hopkins University CSSE COVID-19 repository](https://github.com/CSSEGISandData/COVID-19) (archived March 2023)
- **Files used:**
  - `time_series_covid19_confirmed_global.csv`
  - `time_series_covid19_deaths_global.csv`
- **Licence:** CC BY 4.0
- **Coverage:** 2020-01-22 → 2023-03-09 (1,143 days)
- **Unit of analysis:** Global aggregate (summed across all country/province rows)

## Data Download Instructions

The notebook is designed to download the data automatically on the first run (see **Cell 1**). However, if you need to download the files manually or if the auto-download fails, follow these steps:

1. **Direct Download Links:**
   - **Confirmed Cases:** [Click here to download `time_series_covid19_confirmed_global.csv`](https://raw.githubusercontent.com/CSSEGISandData/COVID-19/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_confirmed_global.csv)
   - **Deaths:** [Click here to download `time_series_covid19_deaths_global.csv`](https://raw.githubusercontent.com/CSSEGISandData/COVID-19/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_deaths_global.csv)

2. **Manual Placement:**
   - Create a folder named `data/raw/` in the root of this project.
   - Save the two downloaded CSVs into that folder.
   - Ensure they are named exactly `confirmed.csv` and `deaths.csv` (or update the file paths in Cell 1 of the notebook to match your filenames).

3. **Expected File Sizes:**
   - `confirmed.csv`: ~2.5 MB
   - `deaths.csv`: ~1.5 MB

An untouched raw copy of the data is preserved in `data/raw/` in this repository to ensure full reproducibility.

## Key Results

| Metric | Baseline (Naive) | ARIMA(1,1,1) |
|---|---|---|
| MAE | 20,823.84 | **20,585.87** |
| RMSE | 22,652.48 | **22,395.30** |

- **ADF test:** statistic = -2.4965, p-value = 0.1163 → series is non-stationary, motivating `d = 1`.
- **Model choice:** ARIMA(1,1,1) — parsimonious, with significant AR (0.954) and MA (-0.609) coefficients.
- **Improvement over baseline:** ~1.1% reduction in MAE. Marginal — typical for simple univariate models on highly volatile pandemic data.

## Repository Structure

```text
project-3-covid-historical-forecasting/
│
├── README.md
├── covid_time_series_analysis.ipynb
├── requirements.txt
├── .gitignore
│
├── data/
│   └── raw/
│       ├── confirmed.csv
│       └── deaths.csv
│
├── figures/
│   ├── 01_global_trends.png
│   ├── 02_rolling_stats.png
│   ├── 03_regional_comparison.png
│   ├── 04_deaths_trend.png
│   ├── 05_distribution_boxplot.png
│   ├── 06_regional_peaks.png
│   ├── 07_cases_vs_deaths.png
│   ├── 08_residual_acf.png
│   └── 09_forecast_comparison.png
│
└── report/
    └── covid_forecasting_brief.pdf
