# Superstore Sales & Profit Analysis – Power BI

Sales grow every year, but does profit? This report finds where the business makes money, where it loses it, and what to change.

## Data
Superstore dataset, a fictional US retailer (~10,000 orders, 2014–2017) – [Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

## What I did
- Data cleaning in Power Query (data types, locale, delivery days column)
- Star schema: FactSales + DimCustomer + DimProduct + DimDate
- DAX measures incl. time intelligence (prior year sales, YoY growth)
- 4-page interactive report
