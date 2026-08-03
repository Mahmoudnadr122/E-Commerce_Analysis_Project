# 📊 Sales & Financial Performance Dashboard - Power BI Report

## 📌 Overview
This repository contains a comprehensive **Power BI Dashboard** designed to track, analyze, and visualize global sales and profit performance across multiple currencies, time periods, and operational metrics.

The dashboard provides key stakeholders and decision-makers with actionable insights into monthly sales trends, peak performance periods, currency distribution, and multi-year comparative analyses.

---

## 📌 LinkedIn
- **LinkedIn Post:** [View Dashboard Discussion on LinkedIn](https://lnkd.in/p/ecp6Fjsw)

This repository contains a comprehensive **Power BI Dashboard** designed to track, analyze, and visualize global sales and profit performance across multiple currencies, time periods, and operational metrics.

---

## 🎯 Key Performance Indicators (KPIs)

At a high level, the report highlights the following summary figures:

- **Total Sales:** **$29.37M**
- **Total Profit:** **$27.02M**
- **Peak Sales Month:** **December ($3,218,871.54)**
- **Peak Profit Month:** **December ($2,961,361.81)**
- **Top Month Sales Volume/Units:** **December (6,240 units)**

---

## 📈 Visualizations & Key Features

### 1. 📅 Monthly Sales & Profit Trend Analysis
- **Total Sales by Month:** Line chart tracking sales trajectory from December through February, highlighting December as the top-performing month ($3.2M).
- **Profit by Month:** Line chart demonstrating corresponding profit trends, showing strong alignment between sales volume and profitability.

### 2. 🌍 Sales Distribution by Currency (`Total_Sales by CurrencyName`)
A detailed breakdown of revenue generated across different currencies:
- **US Dollar ($):** **50.02%** ($14.69M) — *Primary Revenue Source*
- **Australian Dollar ($):** **30.85%** ($9.06M)
- **United Kingdom Pound (£):** **11.54%** ($3.39M)
- **Canadian Dollar ($) & Others:** **6.15%** ($1.81M)
- *Includes legacy/other currencies: Deutsche Mark, French Franc, and unassigned/blank categories.*

### 3. 📊 Historical Multi-Year Sales (`Year's Sales`)
Horizontal bar chart comparing annual revenue performance across historical years (2010 – 2014):
- **2013:** Peak historical sales year (~$16M)
- **2011:** Secondary peak (~$7.5M)
- **2012:** ~$6M

### 4. 🔘 Interactive Slicers & Filters
- **Currency Slicer:** Dynamic filtering by currency (e.g., US Dollar view).
- **Time Intelligence Toggle:** Quick toggle to compare metrics against **Sales_Last_Year**.

---

## 🛠️ Data Model & Technical Stack

- **Tool:** Power BI Desktop
- **Data Source:** Multi-currency Sales & Financial Transactions Dataset
- **DAX Metrics Created:**
  - `Total Sales = SUM(Sales[Amount])`
  - `Total Profit = SUM(Sales[Profit])`
  - `Sales Last Year = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date]))`
  - `Top Month Sales = CALCULATE([Total Sales], TOPN(1, VALUES('Date'[MonthName]), [Total Sales]))`

---

## 🚀 Getting Started / How to Use

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/your-username/powerbi-sales-dashboard.git
   ```
2. **Open the Report:**
   - Launch **Power BI Desktop**.
   - Open the `.pbix` file included in this repository.
3. **Interact with the Dashboard:**
   - Click on currency slicers at the top right to filter the entire report by specific markets.
   - Hover over visual elements for detailed tooltips and data point breakdowns.

---

## 📝 Key Insights & Recommendations

1. **Seasonal Surge in Q4:** December consistently yields the highest sales ($3.2M) and profit ($2.96M). Inventory, marketing campaigns, and staffing should be scaled up ahead of Q4.
2. **Currency Concentration Risk:** Over 80% of revenue is tied to USD and AUD. Hedging strategies or market expansion in GBP/CAD regions could mitigate exchange rate volatility.
3. **Productivity Alignment:** Profit closely mirrors total sales across all months, indicating stable operational margin management across product lines.

---

## ✉️ Contact & Attribution
For questions, suggestions, or contributions regarding this Power BI report, feel free to reach out or submit a pull request!
