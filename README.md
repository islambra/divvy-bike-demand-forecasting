# 🚲 Bike Demand Forecasting and Station-Level Redistribution Using Divvy Data

A Data Science and Machine Learning project focused on forecasting hourly bike demand across Divvy bike-sharing stations in Chicago, USA.

## 📌 Project Overview

Bike-sharing systems face a daily challenge: ensuring that bicycles are available at the stations where people need them.

This project uses historical Divvy bike trip data to develop a machine learning model that predicts the number of trips starting from each station during the next hour.

The predictions can help bike-sharing operators understand demand patterns and support bicycle redistribution planning.

**Main objective:** Predict hourly trip demand for 475 Divvy stations using historical trip records, calendar information, and time-series features.

## 🎯 Project Objectives

- Analyze historical Divvy bike-sharing data.
- Explore hourly, daily, monthly, and yearly demand patterns.
- Clean and preprocess historical trip records.
- Transform individual trips into hourly station-level demand.
- Engineer temporal and historical features.
- Train and compare LightGBM and XGBoost regression models.
- Evaluate forecasting performance against historical baselines.
- Analyze prediction errors and feature importance.

## 📊 Dataset

**Dataset:** [Divvy Bike Trips and Stations Data](https://www.kaggle.com/datasets/mohamedislam25/divvy-dataset-12014-62016)

**Original data provider:** Divvy, Chicago bike-sharing system.

**Geographical coverage:** Chicago, USA.

**Time period:** January 2014 – June 2016.

The dataset contains individual bike trip records and station information.

### Dataset characteristics

| Item | Description |
|---|---|
| Original observations | Individual bike trips |
| Cleaned trips | 7,107,812 |
| Eligible stations | 475 |
| Hourly station records | 8,345,904 |
| Modeling observations | 8,186,304 |
| Target variable | `trip_count` |

The target variable represents the number of trips starting from a particular station during a particular hour.

**Note:** The raw dataset is not included in this repository. Download it directly from Kaggle using the link above.

## 🛠️ Technologies and Libraries

- **Python** – Programming language
- **Pandas** – Data manipulation and preprocessing
- **NumPy** – Numerical computing
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Scikit-learn** – Model evaluation and metrics
- **LightGBM** – Gradient boosting regression
- **XGBoost** – Gradient boosting regression
- **Jupyter Notebook** – Interactive development environment

## 🔬 Project Workflow

### 1. Data Understanding and Exploratory Data Analysis

- Load and combine historical trip files.
- Standardize column names across different data releases.
- Inspect data types, missing values, and duplicates.
- Analyze monthly and yearly trip distributions.
- Explore hourly and weekly demand patterns.
- Investigate station information and changes over time.

### 2. Data Preprocessing

- Remove duplicate trip IDs.
- Handle invalid station IDs and timestamps.
- Select 475 eligible stations.
- Aggregate individual trips into hourly station-level demand.
- Create zero-demand observations only after known station opening dates.

### 3. Feature Engineering

Create temporal and historical features to capture demand patterns.

**Calendar features:**
- Hour of day
- Day of week
- Month
- Year
- Day of year
- Weekend indicator

**Cyclical features:**
- Hour sine and cosine
- Week sine and cosine
- Year sine and cosine

**Historical lag features:**
- 1, 2, 3, 6 and 12 hours
- 24 and 48 hours
- 168 and 336 hours

**Rolling statistics:**
- Rolling mean over 6, 24 and 168 hours.
- Rolling standard deviation over 6, 24 and 168 hours.

Historical features are shifted to ensure that the current target value is never used to calculate its own input features, preventing target leakage.

### 4. Chronological Data Splitting

The dataset is divided chronologically:

| Dataset | Period | Observations |
|---|---|---:|
| Training | Jan 2014 – Dec 2015 | 6,111,504 |
| Validation | Jan 2016 – Mar 2016 | 1,037,400 |
| Testing | Apr 2016 – Jun 2016 | 1,037,400 |

The test set is reserved for final evaluation and is not used for model selection.

### 5. Model Training

Two gradient boosting models were trained and compared:

**LightGBM**
- Poisson regression objective.
- Native categorical feature support.
- Early stopping.
- Learning rate: 0.05.

**XGBoost**
- Poisson regression objective.
- Native categorical feature support.
- Histogram-based tree construction.
- Early stopping.
- Learning rate: 0.05.

The `station_id` feature is handled as a native categorical variable without One-Hot Encoding.

The model with the lowest validation MAE was selected.

### 6. Model Evaluation

The final selected model was retrained using the combined training and validation datasets before evaluating it on the test set.

Evaluation metrics:
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

Additional analysis:
- Historical baseline comparison.
- Actual versus predicted demand.
- Monthly prediction errors.
- Station-level prediction errors.
- Feature importance.
- Residual analysis.

## 📈 Results

### Validation performance

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| LightGBM | 0.3479 | 0.7838 | 0.5992 |
| **XGBoost** | **0.3420** | **0.7820** | **0.6011** |

XGBoost achieved the lowest validation MAE and was selected as the final model.

### Final test performance

| Metric | XGBoost |
|---|---:|
| MAE | 0.7007 |
| RMSE | 1.5071 |
| R² | 0.7202 |

### Comparison with historical baselines

| Forecasting Method | Test MAE |
|---|---:|
| **XGBoost** | **0.7007** |
| Previous week | 0.8897 |
| Previous hour | 0.9281 |
| Previous day | 0.9486 |

The selected XGBoost model achieved a lower test MAE than all three historical baselines.

### Feature Importance

The most important features in the final XGBoost model were:

| Feature | Importance |
|---|---:|
| `lag_1` | 40.34% |
| `lag_168` | 26.39% |
| `lag_336` | 8.04% |
| `lag_24` | 5.45% |
| `rolling_mean_24` | 3.73% |

The results indicate that recent demand and historical weekly demand are particularly useful for predicting future station-level demand.

## ⚠️ Limitations

- The dataset contains completed trips but does not directly show unmet demand.
- Station-level bicycle inventory is unavailable.
- Weather conditions are not included.
- Holidays and special events are not explicitly modeled.
- Hourly aggregation does not capture demand variations within an hour.
- Station locations and capacities can change over time.

Consequently, the model forecasts observed trip demand rather than actual bicycle availability or unmet customer demand.

## 🚀 Future Improvements

- Integrate weather information.
- Include holidays and special events.
- Investigate station-level spatial relationships.
- Explore additional forecasting algorithms.
- Improve prediction accuracy for high-demand stations.
- Develop an interactive demand forecasting dashboard.
- Investigate how forecasts could support bicycle redistribution decisions.

## 💻 How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/divvy-bike-demand-forecasting.git
cd divvy-bike-demand-forecasting
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Download the dataset

Download the dataset from:

https://www.kaggle.com/datasets/mohamedislam25/divvy-dataset-12014-62016

### 4. Open the notebook

Open `notebooks/bike-demand-forecasting.ipynb` using Jupyter Notebook or Kaggle.

**Important:** The notebook currently uses a Kaggle input directory. When running it locally, update `DATA_DIR` to the location of your downloaded dataset.

## 👨‍💻 Author

**Mohamed Islam Brahamia**

Master's Student in Data Science | Full-Stack Developer

- GitHub: [islambra](https://github.com/islambra)
- LinkedIn: [Mohamed Islam Brahamia](https://www.linkedin.com/in/mohamed-islam-brahamia/)

---

⭐ If you find this project useful, feel free to explore the notebook and share your feedback.

**Project Type:** Data Science | Machine Learning | Time-Series Forecasting | Regression
