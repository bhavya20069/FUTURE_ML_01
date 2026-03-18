📊 Sales Forecasting using Linear Regression
Overview

This project predicts monthly sales for 2018 using historical data and a Linear Regression model.
 Features
- Extracts Year & Month from date
- Aggregates monthly sales
- Predicts future sales (2018)
- Visualizes historical vs predicted trends

Tech Stack
Python, Pandas, Matplotlib, Scikit-learn.

How It Works:
1️⃣ Data Preprocessing
Converts Order Date into datetime format
Extracts Year and Month
2️⃣ Data Aggregation
Groups data by Year and Month
Calculates total monthly sales
3️⃣ Model Training
Uses Linear Regression
Features:
Year
Month
Target:
Sales
4️⃣ Prediction
Predicts sales for all 12 months of 2018
5️⃣ Visualization
Plots:
Historical Sales (Blue Line)
Predicted Sales (Red Dashed Line)

Dataset
"stores_sales_forecasting.csv"
Includes Order Date, Sales, and related attributes
Workflow
1. Preprocess data (date conversion , feature extraction)
2. Aggregate monthly sales
3. Train Linear Regression model
4. Predict 2018 sales
5. Plot results
Run
pip install pandas matplotlib scikit-learn
python sales_forecasting.py

Output 
- 2018 monthly predictions
- Trend comparison graph

Future Scope
- Advanced models (ARIMA, LSTM)
- More features for better accuracy.

Conclusion:
This project demonstrates how Linear Regression can be used to forecast future sales based on historical trends. By analyzing monthly sales data, the model provides a simple and effective prediction for 2018. While the approach offers clear insights and visualization, incorporating more advanced models and additional features can further improve accuracy and business decision-making.
