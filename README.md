# Banking-Analytics-Dashboard-PowerBI

## Project Overview

This project focuses on analyzing banking operations and customer transaction activity using Microsoft Power BI.

I developed an interactive Banking Analytics Dashboard using a synthetic banking dataset inspired by JP Morgan Real dataset. The dashboard provides insights into transaction values, customer activity, account balances, loan statuses, and monthly transaction trends.

The objective was to transform raw banking data into meaningful business insights through data modeling, data visualization, and interactive reporting.

## Business Questions

The dashboard was designed to answer the following six business questions:

1. How much money is moving through the bank?
2. Which transaction categories are most popular?
3. Which account type has the highest balance?
4. How many loans are active, closed, or delinquent?
5. Which customer regions are most active?
6. What is the average transaction value?

## Key Performance Indicators (KPIs)

The dashboard includes the following KPI cards:

- **Total Transaction Value:** 2.18M
- **Total Transactions:** 1,400
- **Average Transaction Value:** 1.56K

## Dashboard Visualizations

The report includes:

- Transaction Count by Category – identifies the most frequently used transaction categories.
- Total Balance by Account Type – compares balances across checking, savings, and credit card accounts.
- Loan Count by Status – shows active, closed, and delinquent loans.
- Transaction Count by Region – compares customer transaction activity across regions.
- Transaction Value by Transaction Type – compares debit and credit transaction values.
- Monthly Transaction Trends – tracks transaction value over time.
- Transaction Status Slicer – analyzes completed, failed, and pending transactions.
- Transaction Type Slicer - Transactions either done by credit or debit
- Region Wise Slicer - To see transaction region wise
- Account Type slicer- Flitering by Checking , Credit and Savings account. 

## Tools and Technologies

- Microsoft Power BI
- Power Query – data cleaning and transformation
- Data Modeling – table relationships and cardinality
- DAX – measures and aggregations
- Data Visualization – interactive charts, KPI cards, and slicers

## Data Model

The project uses five tables:

- Customers
- Accounts
- Transactions
- Loans
- Branches

Key relationships:

- Customers → Accounts (One-to-Many)
- Accounts → Transactions (One-to-Many)
- Customers → Loans (One-to-Many)

## Interactive Features

The dashboard includes slicers to filter the report and explore data by:

- Transaction Type
- Transaction Status
- Account Type
- Region

## Key Learnings

Through this project, I practised:

- Cleaning and transforming data using Power Query.
- Building relationships between multiple tables.
- Understanding one-to-many relationships.
- Creating KPI cards and DAX measures.
- Selecting appropriate visualizations for business questions.
- Building an interactive dashboard using slicers.
- Translating data into business insights.

## Project Files

- Power BI dashboard file (`.pbix`)
- Synthetic banking practice dataset (`.xlsx`)

## Disclaimer

This is an independent learning and portfolio project. The dataset is entirely synthetic and does not contain actual JPMorgan Chase customer data or internal banking information. This project is not affiliated with or endorsed by JPMorgan Chase.

---

**Created as part of my journey in Data Analytics and Business Intelligence.**
