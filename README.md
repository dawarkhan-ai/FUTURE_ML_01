# 📊 Sales Forecasting Using Time Series Models

## 📌 Project Overview

This project focuses on forecasting monthly sales using historical data.  
The objective is to analyze past sales patterns, identify trends and seasonality, and build a forecasting model that can predict future sales.

Accurate sales forecasting helps businesses make informed decisions related to inventory management, staffing, budgeting, and marketing planning.

---

## 🎯 Problem Statement

The goal of this project is to:

- Clean and preprocess sales data
- Perform time-based feature engineering
- Build forecasting models using regression and time-series approaches
- Evaluate model performance
- Generate business-friendly sales forecasts
- Provide actionable business insights

---

## 🛠️ Approach

The project was completed in the following stages:

### 1️⃣ Data Cleaning
- Converted date columns into datetime format
- Sorted data chronologically
- Checked for missing values
- Aggregated sales on a monthly basis

### 2️⃣ Feature Engineering
- Extracted Year and Month
- Created a Time Index
- Identified seasonal patterns in the data

### 3️⃣ Exploratory Data Analysis
- Visualized monthly sales trends
- Identified recurring year-end spikes
- Observed strong seasonal behavior

### 4️⃣ Model Building

The following models were implemented:

- Linear Regression
- Improved Linear Regression (with seasonality feature)
- ARIMA
- SARIMA

Each model was evaluated using:
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

---

## 📈 Model Comparison Summary

| Model | MAE | RMSE | Performance |
|-------|------|------|-------------|
| Linear Regression | 18041.63 | 23416.37 | Captured trend only |
| Improved Regression | 11599.75 | 17017.19 | Better accuracy but weak seasonal capture |
| ARIMA | 22608.93 | 30116.61 | Failed to capture seasonality |
| SARIMA | 14128.23 | 17613.13 | Captured trend + seasonality effectively |

Although the improved regression model showed lower MAE, SARIMA was selected as the final model because it successfully captured the seasonal structure and major demand spikes.

---

## 🔮 Final Forecast

Using the SARIMA model, a 12-month sales forecast was generated.

The forecast indicates:
- Continued seasonal fluctuations
- Strong year-end sales peaks
- Stable overall growth trend

This projection provides a realistic outlook for future demand.

---

## 💼 Business Insights

The analysis reveals that sales follow a consistent seasonal pattern, with significantly higher demand in the last quarter of the year.

### How Businesses Can Use This Forecast:

- 📦 Plan inventory levels ahead of peak months
- 📢 Schedule marketing campaigns before high-demand periods
- 👥 Adjust staffing during seasonal surges
- 💰 Improve financial and revenue planning

By leveraging this forecast, businesses can reduce stockouts, optimize operations, and improve profitability.

---

## 🧰 Tools & Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Statsmodels (ARIMA & SARIMA)

---

## 📌 Conclusion

Among all tested approaches, the SARIMA model proved to be the most suitable for monthly sales forecasting due to its ability to model both trend and seasonality.

The final solution provides a practical, business-oriented forecast that can support data-driven decision-making.

---

## 📎 Author

## 📎 Author

**MD Dawar Khan**  
Machine Learning Intern at Future Intern  

Sales Forecasting Internship Project