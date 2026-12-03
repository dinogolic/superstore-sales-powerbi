# Superstore Sales & Profit Analysis – Power BI
# Superstore Sales & Profit Analysis – Power BI

Sales grow every year, but does profit? This report finds where the business makes money, where it loses it, and what to change.

## Data
Superstore dataset, a fictional US retailer (~10,000 orders, 2014–2017) – [Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

## What I did
- Data cleaning in Power Query (data types, locale, delivery days column)
- Star schema: FactSales + DimCustomer + DimProduct + DimDate
- DAX measures incl. time intelligence (prior year sales, YoY growth)
- 4-page interactive report: Overview, Products, Customers & Regions, Conclusions

## Key findings
- Sales grew from $0.47M (2015) to $0.73M (2017), with peaks in Sep, Nov and Dec
- Overall profit margin is only 12.5%
- Furniture sells almost as much as Technology but makes almost no profit; Tables lose ~$18K
- Every discount of 30% or more results in a loss
- Texas is the 3rd largest state by sales but has the biggest loss
- The top customer by sales is unprofitable

## Recommendations
- Cap discounts at 20%
- Review pricing and discounts for tables and bookcases
- Review discount policy in Texas, Ohio, Pennsylvania and Illinois
- Track profit per customer, not only sales
- Plan stock and campaigns for autumn and year-end

## Screenshots
![Overview](pregled.png)
![Products](proizvodi.png)
![Customers and regions](kupci_regije.png)

## Tools
Power BI Desktop, Power Query, DAX
