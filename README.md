
# Building Electricity Consumption Prediction

## Project Overview

This project explores machine learning and time-series forecasting techniques to predict electricity consumption across different building types. By integrating building characteristics, meteorological data, and historical consumption patterns, we developed and evaluated multiple predictive models to improve forecasting accuracy.

Through feature engineering, building-type-specific modeling, and hyperparameter refinement, the final model achieved an approximate SMAPE of **3%**.

## Dataset

The dataset contains electricity consumption records across various building types, including hospitals, schools, apartments, hotels, department stores, and data centers.

Key variables include:

- **Building Characteristics:** Building type, total floor area, cooling area, and energy storage systems (ESS)
- **Weather Conditions:** Temperature, humidity, wind speed, and precipitation
- **Temporal Information:** Hour, date, weekends, and public holidays
- **Target Variable:** Electricity consumption (kWh)

## Data Preprocessing

- Reassessed outlier treatment to preserve valid building-specific characteristics.
- Retained original floor area and cooling area values after evaluating the necessity of logarithmic transformation.
- Addressed multicollinearity by identifying and removing redundant variables.
- Converted energy storage system (ESS) availability into a binary feature.
- Removed power conversion system (PCS) and cooling area variables due to their redundancy with existing features.

## Feature Engineering

### Calendar-Based Features

- Weekend and public holiday indicators
- Department store-specific holiday indicators
- Cyclical encoding of hours and days using sine and cosine transformations

### Weather-Based Features

- Temperature-Humidity Index (THI) to capture the combined effects of temperature and humidity
- Perceived temperature derived from temperature and wind speed

### Time-Series Features

- Lag features to capture historical consumption patterns and temporal dependencies
- Rolling-average features to capture temporal trends and reduce noise

## Modeling Approach

Five predictive models were explored and compared:

| Model | Approach |
|---|---|
| ARIMA | Statistical time-series forecasting |
| CatBoost | Gradient boosting |
| Random Forest | Bagging-based tree ensemble |
| LightGBM | Gradient boosting |
| XGBoost | Regularized gradient boosting |

An initial XGBoost model was trained across all building types. Feature importance analysis revealed that building characteristics, particularly building type and total floor area, played a significant role in electricity consumption prediction.

Based on these findings, we adopted a building-type-specific modeling strategy to better capture heterogeneous consumption patterns.

Hyperparameter refinement, including learning rate adjustments, was performed to improve predictive performance across building categories.

## Model Performance

The initial XGBoost model achieved the following results:

| Evaluation Metric | Score |
|---|---:|
| R² | 0.9940 |
| MAE | 178.5620 |
| MSE | 82,046.8883 |
| SMAPE | 11.2901% |

Following feature engineering, building-type-specific modeling, and hyperparameter refinement, the final model achieved an approximate SMAPE of **3%**, as indicated in the final project presentation.

## Key Findings

- Building-specific characteristics demonstrated greater feature importance than meteorological variables in the XGBoost analysis.
- ARIMA showed limited predictive performance for most building types, suggesting that historical consumption patterns alone were insufficient to capture complex electricity usage.
- Tree-based ensemble models generally outperformed ARIMA and CatBoost in the conducted experiments.
- Building-type-specific modeling helped account for differences in electricity consumption patterns across building categories.
- Feature engineering and model refinement contributed to improved forecasting performance.

## Limitations and Future Work

- Incorporate seasonal demand changes, such as school reopening periods and vacation-related hotel demand.
- Explore additional ensemble architectures and building-specific optimization strategies.
- Further investigate overfitting and improve model generalization.
- Refine building-related features to better represent operational and structural characteristics.

## Technologies and Methods

- Machine Learning
- Time-Series Forecasting
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Hyperparameter Tuning
- XGBoost
- LightGBM
- Random Forest
- CatBoost
- ARIMA

## Project Report

[View Final Project Report (PDF)](./Final_Project_Report.pdf)

The final project presentation provides detailed preprocessing decisions, feature engineering strategies, model comparisons, experimental results, and directions for future improvement.

