PROJECT README – Air Quality Analysis & Prediction (India NCAP Dataset)


1. Project Overview
This project focuses on analyzing, classifying, and forecasting city-level air quality trends in India using daily AQI observations collected between 2015 and 2023 from the Urban Emissions NCAP Portal. The chosen sample city for this analysis is Delhi, but the project framework can be applied to any other city.

Project Pipeline:
Data Sourcing → Data Cleaning → EDA → ML Forecasting → Clustering → Insight Generation

2. Objective & Expected Output
Task 1: Data Insights (EDA) – Graphs & Observations
Task 2: Machine Learning Forecasting – Next-Day AQI Prediction
Task 3: Clustering – Categorizing Pollution Levels
Task 4: AI Seasonal Insights – Monthly Pollution Categorization

3. Dataset Structure
Columns:
- Date
- City
- No. Stations
- Air Quality
- Index Value
- Prominent Pollutant

4. Task Execution (Novintix Alignment)

Task 1 – Exploratory Data Analysis
- Checked missing data and abnormal values
- Plotted AQI trend over time
- Visualized pollutant distribution

Task 2 – Time Series Forecasting (Supervised Learning)
- Prepared continuous date range dataset
- Created lag features for model input
- Built Random Forest Prediction Model
- Evaluated using MAE, RMSE, R²
- Visualized actual vs predicted AQI

Reason for Model Choice:
Random Forest provides robust performance without requiring strict statistical assumptions.

Task 3 – Pollution Level Clustering (Unsupervised Learning)
- Applied KMeans clustering on standardized AQI values
- Classified days into Low, Medium, High pollution groups
- Visualized cluster categories

Task 4 – AI Seasonal Insight Detector
- Calculated monthly average AQI
- Categorized into Clean, Moderate, High
- Extracted seasonal patterns for decisions

5. Model Output Summary (Approx.)
MAE: 9–18 range depending on city
RMSE: Model dependent
R² Score: Acceptable prediction strength

6. Key Insights
- Pollution follows yearly seasonal cycles
- Winter months typically show highest AQI values
- PM10 and PM2.5 frequently dominate pollution
- Forecast model can assist in awareness and planning

7. Tools Used
Language: Python
Libraries: Pandas, NumPy, Matplotlib, Scikit-learn
Approach: End-to-End ML Workflow

8. Execution Steps
1. Open Google Colab
2. Load dataset via provided URL
3. Paste and run notebook code sequentially
4. Analyze results and visualizations

9. Conclusion
This project demonstrates environmental analytics with predictive AI, following Novintix recommended structure for clarity, scalability, and real-world insight generation.

10. Future Enhancements
- LSTM or ARIMA forecasting
- Real-time AQI dashboard
- GIS pollution heatmap
- Public policy recommendation analytics
