# 🏦 HDFC Bank Performance Dashboard
---

## 📌 Project Overview

This project is an interactive **Power BI dashboard** built on a banking dataset covering **500 branches**, **7 cities** and **3 years (Jan 2023 – Dec 2025)**.

It helps bank managers answer questions like:

- How much are we collecting in **deposits** vs. paying out in **withdrawals**?
- Which **branches and zones** are meeting their **deposit targets**?
- Which **transaction channels** (UPI, NEFT, RTGS, ATM...) are used the most?
- How much **EMI** is collected, and which loan products and branches lead?

## 🖼️ Dashboard Screenshots

### Page 1: Executive Overview
![S1](Screenshots/Executive%20Overview.png)

### Page 2: Deposit Target vs Actual
![S2](Screenshots/Deposit%20Target%20VS%20Actual.png)

### Page 3: Transaction Analysis
![S3](Screenshots/Transaction%20Analysis.png)

### Page 4: Loan Repayments
![S4](Screenshots/Loan%20Repayment.png)
---

## 🎥 Video Walkthrough

[▶️ Watch the full explanation here](https://youtu.be/_o9aCmfEHvI)

---
---

## 📂 Dataset

| Table | Type | Description | Rows |
|---|---|---|---|
| `FactTransactions` | Fact | Every bank transaction (amount, type, product, branch) | ~500,000 |
| `FactLoanRepayments` | Fact | EMI payments and outstanding loan balance | ~150,000 |
| `BranchDepositTargets` | Target | Monthly deposit target for each branch | 18,000 |
| `DimBranch` | Dimension | Branch name, city, zone, region | 500 |
| `DimProduct` | Dimension | 10 products (Savings, Home Loan, Credit Card...) | 10 |
| `DimAccount` | Dimension | Customer account details | – |
| `DimDate` | Dimension | Calendar table (2023–2025) | 1,095 |

---

## 🧩 Data Model

A **star schema** with one-to-many relationships (dimension → fact):

```
                 DimDate
                    │
DimAccount ──── FactTransactions ──── DimProduct
                    │
                 DimBranch ──── BranchDepositTargets
                    │
DimAccount ──── FactLoanRepayments ──── DimProduct
```

`BranchDepositTargets` connects to `DimBranch` only. The date match is handled inside a DAX measure using `TREATAS`.

---

## 🧮 Key DAX Measures

```DAX
Total Deposits          = CALCULATE(SUM(FactTransactions[Amount]), FactTransactions[TransactionType] = "Deposit")
Total Withdrawals       = CALCULATE(SUM(FactTransactions[Amount]), FactTransactions[TransactionType] = "Withdrawal")
Net Flow                = [Total Deposits] - [Total Withdrawals]
Total Transactions      = COUNTROWS(FactTransactions)
Active Customers        = DISTINCTCOUNT(FactTransactions[AccountID])
Total EMI Collected     = SUM(FactLoanRepayments[EMIAmount])
Avg Outstanding Balance = AVERAGE(FactLoanRepayments[OutstandingBalance])

Deposit Target =
CALCULATE(
    SUM(BranchDepositTargets[DepositTarget]),
    TREATAS(VALUES(DimDate[Year]),  BranchDepositTargets[Year]),
    TREATAS(VALUES(DimDate[Month]), BranchDepositTargets[Month])
)

Target Achievement % = DIVIDE([Total Deposits], [Deposit Target])
```

---

## 📊 Dashboard Pages

| Page | What it shows |
|---|---|
| **1. Executive Overview** | KPI cards, deposit trend by month, transactions by type, deposits by city |
| **2. Deposit Target vs Actual** | Actual vs target by month, branch-wise achievement %, top branches, region view |
| **3. Transaction Analysis** | Amount by transaction type, product × type matrix, monthly transaction trend |
| **4. Loan Repayments** | EMI collected, average outstanding balance, EMI by loan product and month, top branches |

---

## 🛠️ Tools & Skills Used

- **Power BI Desktop**: report design, slicers, conditional formatting, Top N filters
- **Power Query**: data cleaning and type conversion
- **DAX**: measures, `CALCULATE`, `TREATAS`, `DIVIDE`
- **Data Modeling**: star schema and relationships

---

## 🚀 How to Open This Project

1. Download or clone this repository.
2. Open `HDFC_Dashboard.pbix` in **Power BI Desktop**.
3. If asked, point the data source to the `data` folder and click **Refresh**.

---

## 👩‍💻 Author

**Nemisha Dave**, AI/ML & Data Science
