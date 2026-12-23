# Business Performance Analysis Dashboard — Excel

An interactive Excel dashboard analysing 2,000 business transactions (January 2022 – December 2023) across revenue, expenses, profit, product lines, payment methods, and regions. Built entirely in Excel with PivotTables, PivotCharts, and slicers, so every chart can be filtered and re-cut without touching the raw data.

**Tool:** Microsoft Excel · **Data:** 2,000 transactions, 12 fields · **Workbook:** `Business Performance Analysis Dashboard using Excel.xlsx`

---

## Dashboard

![Business Performance Analysis Dashboard](screenshots/business-performance-dashboard.png)

| Chart | Question it answers |
|-------|---------------------|
| Total Profit by Payment Methods | Which payment method leaves the most profit? |
| Total Revenue by Product Line | Which product lines carry the revenue? |
| Number of Transactions by Region | Where does transaction volume come from? |
| Total Revenue / Expense / Profit by Category | Which categories earn, spend, and keep the most? |
| Average Expense for Each Category | How is average spend distributed across categories? |

---

## Key Findings

- **Scale and margin:** Total revenue is 53.97M against 33.47M in expenses, leaving 20.49M profit — a **38.0% profit margin** across the two years.
- **Healthcare carries revenue:** Healthcare contributes 21.86M, about **40.5% of all revenue** — more than Electronics (10.20M) and Clothing (8.59M) combined. Revenue risk is concentrated in one product line.
- **Cash is the most profitable payment method:** Cash transactions produced 9.01M profit (**44.0% of total profit**), ahead of Credit Card (5.03M), Bank Transfer (3.63M), and PayPal (2.82M).
- **Volume is regionally concentrated:** Africa accounts for 818 of 2,000 transactions (**40.9%**), followed by North America (411) and Europe (314). South America (199) and Asia-Pacific (258) are comparatively under-penetrated.
- **R&D dominates category totals:** R&D is the largest category by revenue, expense, and profit, followed by Sales. HR is the smallest on all three — category comparisons should be read per transaction, not only in totals, since R&D also has the most transactions (843 of 2,000).

---

## Workbook Structure

| Sheet | Contents |
|-------|----------|
| `Dashboard` | The five PivotCharts shown above |
| `Pivot 1` – `Pivot 5` | One PivotTable per chart, each feeding its dashboard visual |
| `Data` | 2,000 transactions: date, revenue, expenses, profit, category, region, department, product line, customer segment, payment method, discount |

### Excel techniques used

- PivotTables and PivotCharts linked so charts update when slicers change
- Slicers for interactive filtering
- Aggregation formulas (SUMIFS / COUNTIFS) for checks against pivot totals
- Conditional formatting and data cleaning before modelling

---

## Repository Structure

```
business-performance-analysis-excel/
│
├── screenshots/
│   └── business-performance-dashboard.png
├── Business Performance Analysis Dashboard using Excel.xlsx
└── README.md
```

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/satyam-katara/business-performance-analysis-excel.git
   ```
2. Open `Business Performance Analysis Dashboard using Excel.xlsx` in **Microsoft Excel**.
3. Use the slicers on the Dashboard sheet to filter by category, region, and payment method; all five charts update together.
4. The underlying PivotTables are on sheets `Pivot 1` to `Pivot 5` if you want to inspect or re-cut any aggregation.

---

## Limitations and Next Steps

- Pivot grand totals ("Total Result") currently appear inside some charts as if they were a category; removing them will make the real category bars easier to compare.
- The category line chart's series labels should be renamed from the raw field names to Revenue, Expense, and Profit.
- Planned: per-transaction averages by category and region, a monthly revenue trend, and discount-versus-profit analysis (discount is present in the data but not yet charted).

---

## Author

**Satyam Katara** — Aspiring Data Analyst
Final-year B.Tech, CSE (Data Science specialisation), HCST Mathura.

- GitHub: https://github.com/satyam-katara
- LinkedIn: https://www.linkedin.com/in/satyamkatara/
- Portfolio: https://satyam-katara-portfolio.vercel.app

## License

This project is intended for educational, portfolio, and demonstration purposes.
