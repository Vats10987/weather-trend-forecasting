# Weather Trend Forecasting

Technical assessment for the **Data Scientist / Analyst** role at **PM Accelerator**.
Author: **Vatsal Gandhi**

Both the **Basic** and **Advanced** parts of the assessment were completed.

---

## PM Accelerator Mission

> By making industry-leading tools and education available to individuals from all backgrounds, we level the playing field for future PM leaders. This is the PM Accelerator motto, as we grant aspiring and experienced PMs what they need most – Access. We introduce you to industry leaders, surround you with the right PM ecosystem, and discover the new world of AI product management skills.
>
> *Source: PM Accelerator, "Our Mission" (pmaccelerator.io)*

---

## Project Overview

This project analyzes the **Global Weather Repository** dataset (Kaggle) to forecast future weather trends. It covers data cleaning, exploratory data analysis, anomaly detection, time-series forecasting with multiple models and an ensemble, and advanced analyses of climate, air quality, feature importance and geography.

- **Dataset:** [Global Weather Repository on Kaggle](https://www.kaggle.com/datasets/nelgiriyewithana/global-weather-repository) (version 1105)
- **Size:** 170,733 rows × 41 features, 268 locations, 16 May 2024 – 12 October 2026
- **Forecast target:** daily global average temperature, built from the `last_updated` timestamp

> **Note on dataset version:** the latest Kaggle version (1106) was published as an empty archive, so the notebook automatically downloads the most recent non-empty version (1105).

---

## Demo Video

[Watch the demo video](https://youtu.be/oktx44sEMIU)

---

## Repository Structure

| File / Folder | Description |
|---|---|
| `Weather_Trend_Forecasting.ipynb` | Main notebook: all code, outputs, charts and findings |
| `Weather Trend Forecasting Report.pdf` | Final report covering all analyses, model evaluations and visualizations |
| `*.png` (e.g. `3_1_temp_precip_trends.png`) | All charts saved by the notebook, numbered by notebook section |
| `5_7_map_*.html` | Interactive maps of temperature, precipitation and PM2.5 (download and open in a browser) |
| `requirements.txt` | Python libraries needed to run the notebook |
| `README.md` | This file |

---

## How to Run

### Option 1: Google Colab (recommended)
The notebook was built and tested in Google Colab.

1. Open `Weather_Trend_Forecasting.ipynb` in [Google Colab](https://colab.research.google.com/) (**File → Upload notebook**, or **File → Open notebook → GitHub** and paste this repository's URL).
2. Click **Runtime → Run all**.
3. When prompted, allow access to Google Drive. The notebook saves the dataset and figures (in a `figures` subfolder) to a folder named `PM Accelerator_TechAssessment` in your Drive.

The dataset is downloaded automatically from Kaggle with `kagglehub`; no manual download is needed.

### Option 2: Run locally
1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd <repository-folder>
   ```
2. Install the libraries:
   ```bash
   pip install -r requirements.txt
   ```
3. Open the notebook in Jupyter:
   ```bash
   jupyter notebook Weather_Trend_Forecasting.ipynb
   ```
4. **Before running**, replace the Google Drive cell (section 1.2) with a local folder, for example:
   ```python
   import os, shutil
   project_dir = 'project_output'
   os.makedirs(project_dir, exist_ok=True)
   dst = os.path.join(project_dir, 'GlobalWeatherRepository.csv')
   shutil.copy(os.path.join(path, 'GlobalWeatherRepository.csv'), dst)
   ```
   The `google.colab` Drive mount only works inside Colab.

---

## Methodology

### 1. Data Cleaning & Preprocessing
- Converted `last_updated` to datetime and removed 1 duplicate record.
- **Missing values:** no blank cells, but 4 negative air-quality placeholders (e.g. −9999) and 17 physically impossible readings (e.g. 79.3 °C, winds above 2,900 kph, pressure outside 870–1085 mb) were treated as missing and filled with each city's median.
- **Outliers:** capped at the 1st/99th percentiles for modeling (36,386 values across 14 columns).
- **Normalization:** Min-Max scaling of 17 numeric features.
- **Country names:** 20 foreign-language/garbled duplicates (e.g. "Inde", "Polônia") standardized using coordinates, reducing 211 names to 191 countries.

### 2. Exploratory Data Analysis
Trends over time, temperature and precipitation distributions, seasonal patterns by hemisphere, and correlations between weather variables.

### 3. Anomaly Detection
- **Isolation Forest** on 9 weather features (1% contamination).
- **Rolling z-score** to detect anomalous days in the global daily series.

### 4. Forecasting
- Daily global average temperature from `last_updated`; low-reading days interpolated.
- Time-based split: 820 training days, 60 test days.
- **Models:** Linear Regression with seasonal (Fourier) features (basic model), SARIMAX, Prophet.
- **Ensembles:** simple average and validation-weighted average.
- **Metrics:** MAE, RMSE, MAPE, R².
- Final 60-day forecast beyond the dataset.

### 5. Advanced Analyses
- **Climate analysis:** climate zones by latitude and hemisphere; year-over-year comparison with a check for reading-time effects.
- **Environmental impact:** Spearman correlation and condition-based comparisons between air quality and weather.
- **Feature importance:** three techniques (Spearman correlation, Random Forest importance, permutation importance).
- **Spatial analysis:** interactive world maps and temperature vs. latitude gradient.
- **Geographical patterns:** comparisons across continents and countries.

---

## Key Results

### Forecasting (60-day test period)
| Model | MAE (°C) | RMSE (°C) | MAPE (%) | R² |
|---|---|---|---|---|
| SARIMAX (1,1,1) + seasonal terms | **0.40** | **0.83** | **1.95** | **0.38** |
| Linear Regression (seasonal) | 0.44 | 0.86 | 2.16 | 0.34 |
| Ensemble (simple average) | 0.45 | 0.87 | 2.18 | 0.33 |
| Ensemble (weighted) | 0.45 | 0.87 | 2.19 | 0.32 |
| Prophet | 0.60 | 0.98 | 2.93 | 0.14 |

SARIMAX was most accurate on the test period, but the model ranking changed on a separate validation period, so the ensemble was used for the final forecast. Global average temperature is forecast to fall from about 19.8 °C (mid-October) to 15.3 °C (mid-December 2026).

### Main Insights
1. **Seasonality dominates temperature**: a simple seasonal model forecasts the daily global average within about 0.4–0.45 °C.
2. **Location matters most**: latitude is the most important feature for temperature (Random Forest R² = 0.931); temperature falls about 0.27 °C per degree of latitude.
3. **Weather affects air quality**: wind and rain are linked to lower NO₂, CO and particulates; heat and sunshine to higher ozone.
4. **Anomalies are mostly storms and extreme dry heat**: 1,708 readings (1%) flagged, concentrated in Iceland, the Gulf and the Pacific islands.
5. **Data collection matters**: reading times shifted from afternoon (2024) to morning (2026) and differ by continent, which creates false year-over-year and regional temperature trends.

See `Weather Trend Forecasting Report.pdf` for full results and charts.

---

## Limitations
- Each row is a single snapshot; shifting reading times bias year-over-year and continent-level temperature comparisons.
- About 2.4 years of data is too short for long-term climate trends.
- An unexplained one-day drop (17 Aug 2026) lowers RMSE and R² for all models.
- Environmental and feature-importance results show associations, not causes.

---

## Tools
Python · pandas · NumPy · matplotlib · seaborn · plotly · scikit-learn · statsmodels · Prophet · pycountry-convert · kagglehub · Google Colab
