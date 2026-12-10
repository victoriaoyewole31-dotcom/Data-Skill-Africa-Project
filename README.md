## Data-Skill-Africa-Project

# DSA class documentation

## Project Topic: Finsight Fianancial Analysis
#### Project Overview
A Power BI dashboard that explains why revenue went up from 2024 to 2025, but profit did not.
##### The Problem
Sales are up, but profit margin is going down. We wanted to find out why.
##### The Data
I used about 4,500 transactions in a Star Schema:

-  FactFinancialTransactions - The main table. Has the money (in Naira), date, and account code.
-  DimAccount  - List of 38 accounts, like Revenue, Cost of Sales, etc.
-  DimBranch - Branches: Lagos, Abuja, Port Harcourt, Kano, etc.
-  DimDepartment - Departments: Sales, Logistics, HR, Finance, etc.
-  DimCostCentre- Cost types: Generator Fuel, Haulage, FX, etc.	



