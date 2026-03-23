# FUTURE_ML_01 – Sales & Demand Forecasting

## Overview
A machine learning model to forecast monthly sales using Linear Regression with time-series feature engineering.

## Tech Stack
- Python, Pandas, NumPy, Scikit-learn, Matplotlib

## Features
- Time-based feature engineering (month, trend index)
- Train/test split evaluation (MAE, RMSE)
- 6-month future forecast with visualization

## Results
- MAE: 23.07
- RMSE: 27.38
## Sales by Category (Bar Chart)
- <img width="695" height="470" alt="3c4f2568-e885-486a-be78-12ed6da7729f" src="https://github.com/user-attachments/assets/1f731b71-1919-48dd-bac6-4fac882cb035" />
## Monthly Sales Trend (Time Series)
- <img width="721" height="470" alt="75ae20f3-a8b7-4808-8f94-c1348fb923f9" src="https://github.com/user-attachments/assets/eb3b4204-d647-4657-8eb4-ab4a670483c6" />
## Discount vs Profit (Important for Analysis)
- <img width="716" height="470" alt="3191a9c1-cee4-4142-a03f-ccb8af244c91" src="https://github.com/user-attachments/assets/6e68e1d3-2dbc-46d5-9ea4-14f793b35c3c" />
## 🤖 Models & Results

| Model                 | MAE ($) | MAPE (%) | R² Score |
| --------------------- | ------- | -------- | -------- |
| **Linear Regression** | ~$35.89 | 4.42%    | 0.645    |
| Random Forest         | ~$38.89 | 4.70%    | 0.550    |
| XGBoost               | ~$41.46 | 4.99%    | 0.517    |
| SARIMA (Weekly)       | —       | —        | —        |

> **Best Model**: Linear Regression achieved the lowest MAPE (4.42%), meaning predictions are on average within ~4.4% of actual sales.

---

## 🛠️ Tech Stack

| Category             | Tools                                        |
| -------------------- | -------------------------------------------- |
| **Language**         | Python 3.x                                   |
| **Data Processing**  | Pandas, NumPy                                |
| **Machine Learning** | Scikit-learn, XGBoost                        |
| **Time Series**      | Statsmodels (SARIMA, seasonal decomposition) |
| **Visualization**    | Matplotlib, Seaborn                          |
| **Environment**      | Jupyter Notebook                             |

---
