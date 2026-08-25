# PhonePe Transactions Analytics Dashboard

An end-to-end **Power BI** dashboard that analyzes **300,000 digital payment transactions** across a PhonePe-style ecosystem — covering transaction value, success rates, service-wise performance, and user demographics — to surface actionable business insights.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-217346?style=flat&logo=microsoftexcel&logoColor=white)
---
<img width="1328" height="768" alt="image" src="https://github.com/user-attachments/assets/0424dcd3-690f-432f-a5b7-80983a56f217" />

## Overview

This project simulates a **real-world fintech analytics use case**, transforming raw transaction and user data into a decision-ready Power BI report. The dashboard tracks transaction volume and value trends, payment success/failure patterns, service-line performance, and user-base composition for the full **2024 calendar year**.

| Metric | Value |
|---|---|
| Total Transactions | **3,00,000** |
| Total Transaction Value | **₹347.4 Cr** (₹3,47,43,21,934) |
| Unique Active Users | **1,00,761** |
| Registered Users | **1,07,658** |
| Overall Success Rate | **95.99%** |
| Time Period Covered | Jan 2024 – Dec 2024 |

---

## Key Insights

- **Value is concentrated in Loans:** Loans make up only **16.7%** of transaction volume (50,000 of 3,00,000 txns) but drive **72.9%** of total transaction value (₹253.25 Cr) — signaling where the real revenue impact lies versus where the volume sits (Money Transfer: 50% of volume, but only ~10.9% of value).
- **High reliability at scale:** The platform sustains a **95.99% success rate** across 3 lakh transactions, with failures (3.33%) and pending transactions (0.68%) forming a small, trackable share of total volume.
- **Weekday-heavy usage:** **71.6%** of transaction value (₹248.7 Cr) is generated on weekdays vs. **28.4%** on weekends, useful for capacity planning and campaign timing.
- **Millennials & Gen X dominate the user base:** Together they make up **~74.7%** of all users (Gen X: 37.4%, Millennials: 37.3%), while Gen Z (20.7%) and Boomers (4.6%) form smaller segments.
- **Stable, low-volatility monthly trend:** Monthly transaction counts stay within a tight **24,040–25,659** band all year (MoM swings of roughly ±5%), indicating consistent, non-seasonal usage rather than sharp spikes.

---

## Dashboard Features

- **KPI Cards** — Total Transaction Value, Total Transactions, Success Rate, Total Users, and Month-over-Month (MoM) Transaction Growth %
- **Trend Analysis** — Month-wise line charts for transaction count, transaction value, and user growth
- **Service-wise Breakdown** — Column chart comparing transaction value across Money Transfer, Loans, Insurance, and Recharge Bills
- **User Demographics** — Donut chart segmenting users by age group (Gen Z, Millennials, Gen X, Boomers)
- **Weekday vs. Weekend Split** — Donut chart comparing transaction share
- **Top Users View** — Column chart of transaction value by top individual users
- **Interactive Filters** — Slicers for Month and Payment Status (Successful / Failed / Pending)

---

## Technical Stack

| Layer | Tools / Techniques |
|---|---|
| **Data Modeling** | Power BI Data Model — Star schema with `All_Transactions` (fact) and `All_Users` (dimension) tables linked via a `Date` dimension table |
| **Data Transformation** | Power Query (M) for cleaning and shaping raw transaction & user data |
| **Calculations** | DAX measures — `SUM`, `COUNT`, `DISTINCTCOUNT`, `CALCULATE`, `DIVIDE`, `DATEADD` for MoM growth |
| **Visualization** | Power BI Desktop — Cards, Line Charts, Column Charts, Donut Charts, Slicers |
| **Report Design** | Custom theme, tooltip pages, and branded layout |

### Key DAX Measures
```dax
Total Transaction Value = SUM(All_Transactions[Amount])

Total Transactions = COUNT(All_Transactions[Transaction_ID])

Successfull Transactions =
    CALCULATE(COUNT(All_Transactions[Transaction_ID]), All_Transactions[Payment_Status] = "Successful")

Success Rate = DIVIDE([Successfull Transactions], [Total Transactions])

Total Users = DISTINCTCOUNT(All_Transactions[User_ID])

Trans PM = CALCULATE([Total Transactions], DATEADD(Date_table[Date], -1, MONTH))

Total Trans MOM% = DIVIDE([Total Transactions] - [Trans PM], [Trans PM], 0)
```

---

## Data Model

**All_Transactions** (300,000 rows)
`Transaction_ID` · `Amount` · `User_ID` · `Service` · `Service Type` · `Payment_Status` · `Reason` · `Date`

**All_Users** (107,658 rows)
`User_ID` · `Name` · `Age` · `Join_Date` · `Age Segment`

**Date Table**
`Year` · `Month` · `MonthNo` · `Quarter` · `QuarterNo` · `Day`

---

## How to Use

1. Clone this repository
   ```bash
   git clone https://github.com/Abhishek-Nayak-2004/<repo-name>.git
   ```
2. Open `Phone_pay_report_final.pbix` in **Power BI Desktop** (free download from Microsoft)
3. Use the Month and Payment Status slicers to explore the data interactively
4. Hover over charts to view detailed tooltips

---

## Project Purpose

Built as part of a data analytics portfolio to demonstrate skills in **data modeling, DAX, dashboard design, and deriving business insights from transactional data** — relevant to Data Analyst and BI Developer roles.

---

## Author

**Abhishek Nayak**
GitHub: [@Abhishek-Nayak-2004](https://github.com/Abhishek-Nayak-2004)
