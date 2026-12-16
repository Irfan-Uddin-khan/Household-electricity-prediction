# Household-electricity-prediction
Household Electricity Consumption Prediction Using Machine learning
Household Electricity Consumption Prediction Using Machine Learning

Project Overview

This project uses Machine Learning to analyze household electricity consumption and predict daily electricity usage based on historical consumption patterns.

The project uses a real-world electricity consumption dataset and compares three different Machine Learning algorithms.

Dataset

- Source: UCI Machine Learning Repository
- Dataset: Individual Household Electric Power Consumption
- Original Records: 2,075,259
- Features: Date, Time, Active Power, Voltage, Current and Sub-metering measurements.

Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

Machine Learning Models

Three regression algorithms were trained and compared:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor

Model Evaluation Results

Model| MAE| RMSE| R² Score
Linear Regression| 4.522| 6.054| 0.364
Decision Tree| 6.003| 7.741| -0.040
Random Forest| 4.285| 5.809| 0.414

Best Performing Model: Random Forest Regressor.

Project Features

- Real-world dataset loading
- Data cleaning and preprocessing
- Daily electricity consumption analysis
- Data visualization
- Machine Learning model training
- Model performance comparison
- Electricity consumption prediction
- Feature importance analysis

Sample Prediction

- Predicted Consumption: 34.79 kWh
- Actual Consumption: 38.60 kWh
- Prediction Error: 3.81 kWh

How to Run

1. Open the Jupyter Notebook in Google Colab.
2. Run the code cells in order.
3. The dataset will be downloaded automatically.
4. View the analysis, graphs, model evaluation and predictions.

Conclusion

The project demonstrates how Machine Learning can be used to analyze historical household electricity consumption and predict daily usage. Among the three tested algorithms, Random Forest achieved the best results.

---

Project Type: Academic Machine Learning Project
Language: Python
Platform: Google Colab and GitHub
