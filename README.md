# Debit & Credit Transaction Analysis (Power BI)

An interactive Power BI dashboard built on 100,000 bank transactions (Jan to Dec 2024). It shows how much money moves, where the risk is, and how stable the business is.

![Dashboard](https://github.com/irfankhan0915/credit-debit-pbi-dashboard/blob/main/D%26C%20dashboard%20SNAPSHOT.png)

## Dataset
- Source: provided by my training class (for learning purposes)
- 100,000 transactions, 12 columns, currency INR
- 6 branches, 6 banks, 3 payment methods (Bank Transfer, Credit Card, Debit Card)
- Date range: 1 Jan 2024 to 1 Dec 2024
- Data checked: 0 blanks, 0 duplicates

## What I did
1. Checked the data quality in Excel
2. Created a High Risk Flag (top 10% of transactions by amount)
3. Loaded the data into Power BI and set the data types in Power Query
4. Added Month and Month No columns for time analysis
5. Wrote DAX measures for the KPIs
6. Built KPI cards, charts and slicers
7. Checked the dashboard numbers against the source data

## Dashboard
- **7 KPI cards:** Total Credit, Total Debit, Net Amount, Avg Transactions per Day, Avg Transactions per Month, Credit to Debit Ratio, Account Activity Ratio
- **7 charts:** Month Wise Transaction Amount, High-Risk Flag, Transaction Method, Amount by Branch, Volume by Bank, Transaction Count per Month, Suspicious Transaction Frequency
- **4 slicers:** Branch, Transaction Type, Risk Flag, Month
- A "Clear all slicers" button

## Key numbers
| KPI | Value |
|---|---|
| Total credit | Rs. 12.76 Cr |
| Total debit | Rs. 12.73 Cr |
| Net amount | Rs. 318K |
| Credit to debit ratio | 100.25% |
| Avg transactions per day | 274 (100,000 transactions / 365 days) |
| Avg transactions per month | 8,333 |
| High-risk transactions | 10,000 (10% of all) |

## Key insights
- Credit and debit are almost equal, so money in and money out is balanced.
- High-risk transactions are 10% of the count but about 19% of the total value.
- Work is spread evenly: branches handle Rs. 41.7M to Rs. 42.9M, banks handle 16,390 to 16,777 transactions, and each payment method has about 33%.
- Monthly amounts are steady at Rs. 21.7M to Rs. 24.0M from January to November.
- December looks low because the data has only 1 December.

## DAX measures (examples)
```dax
Total Credit = CALCULATE([Total Amount], Credit_Debit_Summary[Transaction Type] = "Credit")
Credit To Debit Ratio = DIVIDE([Total Credit], [Total Debit])
High Risk Txns = CALCULATE([Total Transactions], Credit_Debit_Summary[High Risk Flag] = "High Risk")
```

## Files in this repository
- `Credit & Debit Dashboard.pbit`: Power BI template (dashboard design, model and DAX measures)
- `data/Debit-Credit_Analysis.xlsx`: prepared data used by the dashboard
- Dashboard snapshot: screenshot of the final dashboard
- `README.md`: project description

## How to open
1. Download the `.pbit` file and the `data/Debit-Credit_Analysis.xlsx` file.
2. Open the `.pbit` file in Power BI Desktop.
3. If Power BI asks for the file or shows a "file not found" error, go to Transform data > Data source settings > Change Source, and select the downloaded Excel file.
4. Click Close & Apply. The dashboard will load with the data.

## Tools
Power BI, DAX, Power Query, Excel

## Author
Irfan Khan
