# Banking-Project-Using-AI

# 🏦 Banking Analytics Dashboard Using Power BI & SQL

---
### Dashboard Link

https://app.powerbi.com/groups/me/reports/ddcb083a-0593-4295-8c82-691700a3c569/b87cbed08d276a07a29c?experience=power-bi

## 📊 Dashboard Overview

This project provides an end-to-end **banking analytics solution** to analyze customer behavior, account activity, transactions, and balances.  
The dashboard enables banks and financial analysts to monitor **inactive accounts, transaction trends, customer demographics, and account performance** for better operational and strategic decision-making.

---

## 🧩 Problem Statement

Banks manage large volumes of customer, account, and transaction data that often contain **data quality issues** such as inconsistent formats, missing values, and mismatched references.  
This project aims to:

- Clean and integrate banking data using **SQL**
- Identify **inactive accounts**
- Analyze **monthly transaction trends**
- Understand **customer demographics** by gender and age group
- Monitor **account balances and transaction behavior**

The insights help banks improve **customer engagement, risk monitoring, and operational efficiency**.

---

## 🛠 Tools & Technologies Used

- SQL (Data Preparation & Cleaning)
- Power BI Desktop
- Power BI Service
- Power Query Editor
- DAX (Data Analysis Expressions)

---

## 📂 Dataset Information

The project uses three primary tables:

- **Customers**
- **Accounts**
- **Transactions**

These tables were combined into a single analytical dataset using SQL joins.

---

## 🔄 Data Preparation Using SQL

### Database Creation & Table Setup
- Created a dedicated database for the project
- Designed **Customers, Accounts, and Transactions** tables
- Inserted sample and synthetic data to simulate real-world inconsistencies

### Data Integration (SQL Join)

```sql
SELECT
    t.TransactionID,
    t.AccountID AS Transaction_AccountID,
    t.TransactionDate,
    t.Type AS TransactionType,
    t.Amount,
    t.Description,
    t.Currency,
    a.AccountID AS Account_AccountID,
    a.CustomerID AS Account_CustomerID,
    a.Type AS AccountType,
    a.OpenDate,
    a.Balance,
    c.CustomerID,
    c.Name,
    c.Gender,
    c.DateOfBirth,
    c.Address,
    c.Email,
    c.Phone
INTO CombinedBankingDataset
FROM Transactions t
LEFT JOIN Accounts a ON t.AccountID = a.AccountID
LEFT JOIN Customers c ON a.CustomerID = c.CustomerID
````

---

## 🔄 SQL Data Cleaning

* Standardized **date formats** across all tables
* Allowed mixed date formats and converted them to a common structure
* Retained mismatched keys intentionally to test real-world dirty data scenarios

---

## 🔄 Power BI Data Cleaning (Power Query)

After importing data into Power BI:

* Replaced **NULL values** with `"Unknown"` in the `Description` and `Name` columns
* Standardized currency values:

  * `usd` → `USD`
* Standardized account type values:

  * `currency`, `CURRENCY` → `Currency`
* Converted all date-related columns to **Date** data type
* Loaded the cleaned dataset into the Power BI model

---

## 📐 DAX Measures – KPI 1 (Transaction & Account Activity)

### Count of Transactions

```DAX
Count of transactions =
COUNT(CombinedBankingDataset[TransactionID])
```

### Monthly Transaction Amount

```DAX
Monthly Transaction Amount =
CALCULATE(
    SUM(CombinedBankingDataset[Amount]),
    ALLEXCEPT(
        CombinedBankingDataset,
        CombinedBankingDataset[TransactionDate].[Month]
    )
)
```

### Total Balance

```DAX
Total Balance =
SUM(CombinedBankingDataset[Balance])
```

### Inactive Accounts

```DAX
Inactive Accounts =
CALCULATE(
    DISTINCTCOUNT(CombinedBankingDataset[Account_AccountID]),
    FILTER(
        VALUES(CombinedBankingDataset[Account_AccountID]),
        CALCULATE(MAX(CombinedBankingDataset[TransactionDate])) < TODAY() - 90
    )
)
```

---

## 📐 DAX Measures – KPI 2 (Customer & Account Insights)

### Customer Count by Gender

```DAX
Customer Count by Gender =
DISTINCTCOUNT(CombinedBankingDataset[CustomerID])
```

### Account Count by Type

```DAX
Account Count by Type =
COUNT(CombinedBankingDataset[Account_AccountID])
```

### Monthly Transaction Balance

```DAX
Monthly Transaction Balance =
CALCULATE(
    SUM(CombinedBankingDataset[Balance]),
    ALLEXCEPT(
        CombinedBankingDataset,
        CombinedBankingDataset[TransactionDate].[Month]
    )
)
```

---

## 📐 Calculated Columns

### Customer Age

```DAX
Customer Age =
DATEDIFF(
    CombinedBankingDataset[DateOfBirth],
    TODAY(),
    YEAR
)
```

### Customer Age Group

```DAX
Customer Age Group =
SWITCH(
    TRUE(),
    [Customer Age] <= 25, "≤25",
    [Customer Age] <= 35, "26-35",
    [Customer Age] <= 50, "36-50",
    "51+"
)
```

---

## 📊 Dashboard Pages Overview

### 📄 Page 1 – Account & Transaction Overview

* Inactive accounts by year and month
* Total balance by account type
* Total transaction amount by customer name
* Monthly transaction amount trends
* Transaction count by transaction type (Credit vs Debit)

---

### 📄 Page 2 – Customer & Balance Analysis

* Monthly transaction balance trends
* Total balance by customer name
* Account count by account type
* Customer distribution by gender
* Customer count by age group

---

## 📸 Dashboard Snapshots

### Page 1 – Account & Transaction Overview

![Banking Overview](dashboard_page1.png)

### Page 2 – Customer & Balance Analysis

![Customer Analysis](dashboard_page2.png)

---

## 🔍 Key Insights

* A consistent number of accounts remain **inactive for over 90 days**
* Current accounts show significantly higher balance fluctuations
* Monthly transaction amounts peak during specific months
* Credit and Debit transactions are evenly distributed
* Certain customers contribute disproportionately to negative balances
* Customer distribution is evenly spread across age groups
* Gender distribution highlights balanced customer participation

---

## 🚀 Deployment

* Dashboard developed in **Power BI Desktop**
* Ready for deployment to **Power BI Service**
* Data prepared using **SQL and Power BI transformations**

---

## ✅ Conclusion

This project demonstrates a **realistic banking analytics use case**, handling dirty data, inconsistent formats, and mismatched keys.
It showcases strong skills in **SQL data preparation, Power BI modeling, DAX calculations, and dashboard design**, providing actionable insights for banking operations and customer analytics.

---

