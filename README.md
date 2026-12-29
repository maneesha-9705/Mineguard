# Mineguard
This project implements a machine learning workflow for time-series forecasting in underground coal mining. Utilizing a feature set derived from environmental sensors and operational flags—such as methane concentrations, cutting status, and drainage activity—the model forecasts future levels for sensor MM263.  

The pipeline includes strict chronological data splitting, extensive feature engineering with lag and rolling statistics, and a HistGradientBoostingRegressor model. Model performance is rigorously benchmark against a Persistence baseline, evaluating metrics including MAE, RMSE, and R².
