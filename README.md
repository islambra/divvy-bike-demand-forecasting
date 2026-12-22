# 🚲 Bike Demand Forecasting Using Divvy Data

## Overview

A Machine Learning project that predicts hourly bike-sharing demand across Divvy stations in Chicago, USA, using historical trip data.

The objective is to identify demand patterns and help improve bicycle availability and redistribution planning.

## Kaggle Resources

- **Dataset:** [Divvy Bike Trips Dataset (2014–2016)](https://www.kaggle.com/datasets/mohamedislam25/divvy-12014-62016)
- **Notebook:** [Bike Demand Forecasting](https://www.kaggle.com/code/mohamedislam25/bike-demand-forecasting)

## Technologies

- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn
- LightGBM
- XGBoost

## Methodology

1. Exploratory Data Analysis (EDA).
2. Data cleaning and preprocessing.
3. Hourly station-level demand aggregation.
4. Feature engineering (temporal, cyclical, lag and rolling features).
5. Chronological data splitting.
6. LightGBM and XGBoost model training.
7. Model evaluation and comparison.

## Model Results

Two machine learning models were evaluated:

| Model | Validation MAE |
|---|---:|
| LightGBM | 0.3479 |
| **XGBoost** | **0.3420** |

**Final XGBoost Test Performance**

| Metric | Score |
|---|---:|
| MAE | 0.7007 |
| RMSE | 1.5071 |
| R² | 0.7202 |

XGBoost achieved the best validation performance and outperformed the historical forecasting baselines on the test set.

## Installation

Install the required Python dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn lightgbm xgboost jupyter
```

## Future Improvements

- Integrate weather and holiday information.
- Improve station-level demand forecasting.
- Develop an interactive demand visualization dashboard.

## Author

**Mohamed Islam Brahamia**

Master's Student in Data Science | Full-Stack Developer

[GitHub](https://github.com/islambra) · [LinkedIn](https://www.linkedin.com/in/mohamed-islam-brahamia/)
