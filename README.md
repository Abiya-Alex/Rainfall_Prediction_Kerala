# Rainfall Prediction in Kerala using SMA and LSTM

## Project Overview
This project documents a research study on predicting annual rainfall in Kerala using a hybrid approach of Simple Moving Average (SMA) and Long Short-Term Memory (LSTM) networks. SMA smooths historical rainfall data, reducing noise, while LSTM captures long-term temporal dependencies for improved forecasting.

## Author
Abiya Alex  
Research Intern, IIIT Kottayam  
May 2024 – September 2024

## Motivation
Kerala frequently experiences extreme rainfall and flooding. For example, the 2018 Kerala floods were 42% above normal rainfall, highlighting the limitations of traditional forecasting techniques. This project aims to improve rainfall predictions using data-driven approaches.

## Methodology
1. Data Collection & Preprocessing
   - Annual rainfall data (1901–2015) from multiple meteorological sources.
   - SMA applied to reduce short-term fluctuations.
   - Data normalized and split: 80% training, 20% testing.
2. Model Architecture
   - LSTM network with two layers (50 units each) + Dense output layer.
   - Time step: 10 years.
   - Training: 100 epochs, batch size 32, Adam optimizer, MSE loss.
3. Evaluation Metrics
   - MAPE: Mean Absolute Percentage Error  
   - MSE: Mean Squared Error  
   - RMSE: Root Mean Squared Error  

## Key Results
- SMA preprocessing improved model stability and trend capture.
- LSTM accurately learned long-term rainfall patterns.
- Deviations observed during extreme rainfall periods (e.g.,2012–2014, early 2000s).
- Metrics like MAPE, MSE, RMSE provided complementary perspectives on performance.

## Observations & Insights
- SMA ensures stable inputs for LSTM , reducing noise impact.
- LSTM effectively learns temporal dependencies in annual rainfall data.
- Extreme rainfall events remain challenging to forecast.
- Future improvements:
  - Include additional meteorological features (temperature, humidity, wind).
  - Ensemble methods or finer-grained monthly/daily data.


