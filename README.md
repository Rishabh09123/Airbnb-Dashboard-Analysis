# Airbnb Listings Dashboard — Chicago & New Orleans

## Project Overview
End-to-end data analytics project analyzing 9,906 
Airbnb listings across Chicago and New Orleans.

## Tools Used
- Python (Pandas, NumPy)
- Jupyter Notebook / Google Colab
- Power BI Desktop
- Excel

## Dataset
- Chicago listings: 3,263 unique listings
- New Orleans listings: 6,643 unique listings
- Combined: 9,906 rows × 31 columns

## Data Cleaning Steps
- Removed 6,200+ duplicate records
- Handled missing values with city-level median imputation
- Capped price outliers at 99th percentile
- Standardised neighbourhood names
- Created 14 new derived columns

## Dashboard Pages
1. Overview — City comparison, review activity, map
2. Property Analysis — Neighbourhoods, room types
3. Pricing Analysis — Price by room type, location
4. Host Analysis — Host type comparison, top hosts

## Key Insights
- New Orleans has 2x more listings than Chicago
- 83.6% of listings are Entire home/apt
- Hotel rooms are priciest at $657/night avg
- 61% listings managed by multi-listing hosts
- Single-listing hosts get more reviews (93 vs 78)

## Project Structure
airbnb_cleaning_pipeline.ipynb — Data cleaning notebook
airbnb_cleaned.csv — Cleaned dataset
Airbnb_PowerBI_Ready.xlsx — Power BI ready Excel file
Airbnb_Dashboard.pbix — Power BI dashboard file
