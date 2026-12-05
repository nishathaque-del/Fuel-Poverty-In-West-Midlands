# Fuel Poverty in the West Midlands: Business Analytics for Renewable Energy

MS Business Analytics & Technologies dissertation, University of Greater Manchester (2025). Mark: 80%.

## The question
How can business analytics help local authorities target renewable energy at the households most affected by fuel poverty in the West Midlands Combined Authority (WMCA) area?

## Data
Public data for the 7 WMCA local authorities, 2019–2023:
- **DESNZ**: sub-regional fuel poverty statistics
- **ONS**: income and socio-economic indicators
- **WMCA / EPC data**: housing energy-efficiency ratings and regional figures

The raw data files are not included here; they are freely available from the sources above.

## Methods
- Data cleaning and preparation in Python (Pandas): missing-value imputation, type conversion, one-hot encoding, normalisation
- Exploratory and correlation analysis (Matplotlib, Seaborn)
- Forecasting with ARIMA, ETS, LSTM, linear regression and Random Forest (Scikit-learn)
- Geospatial hotspot mapping (GeoPandas, QGIS)
- Multi-criteria decision analysis (MCDA) and cost-benefit analysis of community solar and microgrids

## Key findings
- **Housing efficiency drives fuel poverty more than income:** the share of EPC E–G homes correlates at +0.75 with fuel poverty rates, against −0.34 for income.
- **Forecasting:** ARIMA gave the most accurate short-term forecasts (MAE 0.05) and LSTM performed best over the longer term (RMSE 0.08). Random Forest reached RMSE 1.63.
- **Where to act:** Birmingham and Wolverhampton, followed by Coventry and Sandwell, are the priority areas for targeted retrofit and community renewable schemes.

## Limitations
The annual series is short (2019–2023), so forecasts are indicative rather than conclusive, and ARIMA diagnostics showed a weak fit to the panel data.

## How to run
Open `fuel_poverty_analysis.ipynb` in Google Colab using the badge at the top of the notebook, upload the source data files when prompted, and run all cells.

## Author
Nishat Salsabil Haque · [LinkedIn](https://www.linkedin.com/in/snishat-haque)
