# Superstore Sales Dashboard - Tableau

## Project Overview

A business intelligence dashboard built independently in Tableau to analyze sales performance, profitability, and discount impact across a US retail superstore. The goal was to answer three real business questions using data, not just build charts.

---

## Dashboard Preview

![Superstore Sales Dashboard](dashboard.png)

---

## Business Questions Answered

1. **Which regions and product categories are profitable and which are not?**
2. **Is there a sales growth trend and any seasonal pattern?**
3. **What is the impact of discounting on profit?**

---

## Key Insights

- **Central region is a problem.** It has strong sales but the lowest profit of all four regions. Root cause is excessive discounting, not weak demand.
- **Furniture Tables are loss-making.** Negative profit of -$17,725 means every table sold costs the business money. Pricing or discount policy needs urgent review.
- **Discount above 30% almost always kills profit.** The scatter plot confirms a clear negative correlation between discount rate and profit across all regions.
- **Sales are growing year over year** with a consistent November spike indicating seasonal buying behavior.

---

## Recommendations

The core issue is an undisciplined discount strategy. Specifically:

- Implement a discount cap — no product discounted above 30% without management approval
- Audit Furniture category pricing, especially Tables and Bookcases
- Focus growth investment on Technology category which shows healthy margins

---

## Dashboard Components

| Sheet | Chart Type | Purpose |
|---|---|---|
| Sales and Profits by Region | Dual Axis Bar + Line | Compare sales vs profit gap per region |
| Discount vs Profit Analysis | Scatter Plot with Trend Line | Prove discount-profit negative correlation |
| Sales Trend Over Time | Line Chart | Show growth trend and seasonality |
| Profit by Category and Sub-Category | Treemap | Identify profitable vs loss-making products |

---

## Dataset

- **Source:** [Superstore Dataset - Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- **Size:** ~10,000 rows
- **Fields used:** Sales, Profit, Discount, Region, Category, Sub-Category, Order Date, Segment

---

## Tools Used

- Tableau Public
- Microsoft Excel (data inspection)

---

## How to View

1. Download the `.twbx` file from this repository
2. Open it in [Tableau Public](https://public.tableau.com) (free)
3. All data is embedded — no external connections needed

---

## Author

**Rubab** — BS Computer Science (AI/ML), University of Gujrat  
Aspiring Data Analyst and ML Engineer
