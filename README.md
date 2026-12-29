# Hostel Expense & Profit Optimizer

An exploratory data analysis (EDA) and scenario forecasting project built in Python using anonymized hostel operations data (20 residents, 24 beds).

## Objectives
- Clean and analyze monthly rent collection and expense data using Pandas
- Calculate core financial KPIs (Rent Collected, Pending Dues, Total Expenses, Net Profit, Profit Margin %)
- Visualize expense distribution and monthly cash flow with Matplotlib & Seaborn
- Flag high-cost expense categories (>25% of total budget)
- Forecast next month's expenses and profit under cost-inflation scenarios using NumPy

## Key Insights (Dec 2026)
- **Total Rent Collected:** ₹87,700
- **Total Pending Dues:** ₹15,000
- **Total Expenses:** ₹60,500
- **Net Profit:** ₹27,200 (31.01% margin)
- **Top Cost Driver:** Mess/Groceries (₹32,000 — flagged as a high-cost category)

## Visuals
![Hostel Analysis Charts](hostel_analysis_charts.png)

## Tech Stack
- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Google Colab

## Files
- `Hostel_Expense_Profit_Optimizer.ipynb` — Full analysis notebook
- `rent_tracker.csv` — Anonymized rent collection dataset
- `expenses.csv` — Categorized hostel expense dataset
- `hostel_analysis_charts.png` — Exported summary charts
