## Data-Skill-Africa-Project

# DSA class documentation

## Project Topic: Finsight Fianancial Analysis
### Project Overview
A Power BI dashboard that explains why revenue went up from 2024 to 2025, but profit did not.
#### The Problem
Sales are up, but profit margin is going down. We wanted to find out why.
#### The Data
I used about 4,500 transactions in a Star Schema:

-  FactFinancialTransactions - The main table. Has the money (in Naira), date, and account code.
-  Account  - List of 38 accounts, like Revenue, Cost of Sales, etc.
-  Branch - Branches: Lagos, Abuja, Port Harcourt, Kano, etc.
-  Department - Departments: Sales, Logistics, HR, Finance, etc.
-  CostCentre- Cost types: Generator Fuel, Haulage, FX, etc.	
#### Key Calculations

- Total Revenue = CALCULATE(SUM(FactFinancialTransactions[AmountNGN]), DimAccount[AccountType] = "Revenue")
- Cost of Sales = CALCULATE(SUM(FactFinancialTransactions[AmountNGN]), DimAccount[AccountType] = "Cost of Sales")
- Gross Profit = [Total Revenue] - [Cost of Sales]
- Operating Expenses = CALCULATE(SUM(FactFinancialTransactions[AmountNGN]), DimAccount[AccountType] = "Operating Expense")
- Net Profit Before Tax = [Gross Profit] - [Operating Expenses] + [Other Income] - [Other Expenses]
- Gross Margin % = DIVIDE([Gross Profit], [Total Revenue], 0)
- Net Margin % = DIVIDE([Net Profit Before Tax], [Total Revenue], 0)
#### What I found
Profit dropped because 3 costs went up too much:

1. Generator Fuel (ACC016) - Fuel cost rose a lot in 2025 because of bad grid power and high fuel price.
2. Customs Clearing (ACC007) - Cost of importing goods rose because of higher customs duty and port charges.
3. FX Losses (ACC037) - Naira devaluation made imports more expensive to pay for.
#### What I recommend

-  Use Solar: Move big hubs (Lagos, Abuja, Port Harcourt) to solar-hybrid to cut diesel cost.
-  Manage FX:Use FX forward contracts and buy more materials locally.
-  Fix Logistics: Renegotiate haulage contracts and combine deliveries.

### Tools Used

- Excel files for data cleaning- [View Dataset](FinSight_Financial_Analytics_Project.xlsx)
- Power Query editor for data transformation- [View Here](FINSIGHT-%20Dashboard.pbix)
- Power BI Desktop for dashboards and visualizations- [View Dashboard](FINSIGHT-%20Dashboard.pbix)

### Dashboard Visualization
![FinSight Dashboard](Dashboard.png)

  





 





