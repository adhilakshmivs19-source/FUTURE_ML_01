# Sales & Demand Forecasting for Businesses

## Machine Learning Task 1 – Future Interns (2026)

### Project Overview
This project focuses on predicting future sales using historical retail sales data. A Machine Learning model is developed using the Random Forest Regression algorithm to analyze past sales patterns and forecast future sales.

The project helps businesses understand sales trends and make better decisions regarding inventory management, demand planning, and business operations.

## Objectives
- Analyze historical sales data.
- Perform data cleaning and preprocessing.
- Explore sales trends through visualizations.
- Create date-based and lag features.
- Build a Machine Learning forecasting model.
- Evaluate model performance.
- Forecast future sales for the next 30 days.

## Dataset
**Dataset Name:** Store Sales – Time Series Forecasting

**Source:** Kaggle

https://www.kaggle.com/competitions/store-sales-time-series-forecasting

The dataset contains historical store sales information, including date, store number, product family, sales, and promotion details.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- VS Code

## Machine Learning Algorithm
**Random Forest Regressor**

The Random Forest algorithm is used to learn patterns from historical sales data and predict future sales.

## Project Workflow
1. Dataset Collection
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Train-Test Split
6. Model Training
7. Model Evaluation
8. Future Sales Forecasting
9. Data Visualization
10. Business Insights

## Features Created
- Year
- Month
- Day
- Day of Week
- Lag 1
- Lag 7
- Lag 14
- Lag 28
- 7-Day Rolling Mean
- 28-Day Rolling Mean

## Model Evaluation Metrics
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

## Future Forecasting
The trained model is used to predict sales for the next 30 days using historical sales patterns and lag-based features.

## Business Benefits
- Helps businesses plan inventory.
- Supports demand forecasting.
- Helps identify sales trends.
- Improves business planning.
- Supports data-driven decision-making.

## Project Structure

```text
FUTURE_ML_01/
│
├── dataset/
├── outputs/
│   ├── sales_predictions.csv
│   ├── future_sales_forecast.csv
│   └── sales_forecasting_model.pkl
│
├── Sales_Forecasting.ipynb
├── README.md
└── requirements.txt
```

## Conclusion
This project demonstrates how Machine Learning can be applied to historical retail sales data to forecast future demand. The Random Forest Regression model provides a foundation for sales prediction and supports better business planning.

## Internship
**Future Interns – Machine Learning Task 1 (2026)**