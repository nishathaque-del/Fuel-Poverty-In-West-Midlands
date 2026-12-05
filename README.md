# Powering Up with Data: Business Analytics for Renewable Energy & Fuel Poverty in the West Midlands

MSc Business Analytics & Technologies dissertation, University of Greater Manchester (2025). Mark: 80%.

## The question
How can business analytics help target renewable energy at the households most affected by fuel poverty in the West Midlands Combined Authority (WMCA) area?

## Data
Public data for the 7 WMCA local authorities, 2019–2023:
- **DESNZ**: sub-regional fuel poverty statistics
- **ONS**: income and socio-economic indicators
- **WMCA / EPC data**: housing energy-efficiency ratings, energy costs and regional figures

The raw data files are not included here; they are freely available from the sources above.

## Process
1. **Data preparation (Python, Pandas):** combined the sources into one dataset, filled missing values (median for numbers, mode for categories), dropped rows with too much missing data, converted data types, one-hot encoded categories and normalised the features.
2. **Exploratory analysis (Matplotlib, Seaborn):** compared fuel poverty, income, energy costs and EPC ratings across local authorities and years, and tested correlations between them.
3. **Forecasting:** modelled fuel poverty trends with ARIMA, ETS, LSTM, linear regression and Random Forest (Scikit-learn), and compared their accuracy.
4. **Geospatial analysis (GeoPandas, QGIS):** mapped fuel poverty hotspots and renewable energy uptake by local authority.
5. **Decision analysis:** prepared the data for multi-criteria decision analysis (MCDA) and cost-benefit analysis of community solar and microgrids.

## Key findings
- **Above the national rate:** fuel poverty averaged 16.7% across the West Midlands, against 11% nationally.
- **Housing efficiency matters more than income:** the share of EPC E–G homes correlated at +0.75 with fuel poverty, against −0.34 for income.
- **Where it's worst:** Birmingham and Wolverhampton had the highest rates throughout, peaking in 2022; Solihull stayed lowest. Forecasts show a slight fall to 2025, but the gap between areas persists.
- **Renewables aren't reaching fuel-poor areas:** only 5–7% of people in fuel-poor areas could access community solar or microgrids. High upfront costs, low awareness and a lack of targeted incentives were the main barriers.
- **Model comparison:** ETS was the most reliable model for the short annual series. ARIMA gave the best short-term accuracy (MAE 0.05) and LSTM captured the longer-term trend (RMSE 0.08); Random Forest reached RMSE 1.63.

## Recommendation
Prioritise retrofit and community renewable schemes for EPC E–G homes in Birmingham, Wolverhampton, Coventry and Sandwell, and use this analytics framework to track hotspots over time.

## Limitations
The annual series is short (2019–2023), so forecasts are indicative rather than conclusive, and ARIMA diagnostics showed a weak fit to the panel data. The MCDA stage was prepared but not fully run.

## How to run
Open `fuel_poverty_analysis.ipynb` in Google Colab using the badge at the top of the notebook, upload the source data files when prompted, and run all cells.

## Author
Nishat Salsabil Haque · [LinkedIn](https://www.linkedin.com/in/snishat-haque)
