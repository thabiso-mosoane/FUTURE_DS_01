# FUTURE_DS_01: Business Sales Performance Analytics

Task 1 of the **Future Interns Data Science & Analytics Internship** (December 2026 to January 2027).

**Author:** Thabiso Mosoane

## Deliverable

A client-ready analysis report with insights and recommendations: [`Business_Sales_Report.pdf`](Business_Sales_Report.pdf) (also available as [HTML](Business_Sales_Report.html)). The full code is in the notebook.

## Objective

Analyse business sales data to find revenue trends, top-selling products, high-value categories, and regional performance, then turn the findings into actionable recommendations for the business.

## Dataset

[Superstore Sales Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) from Kaggle: 9,994 order lines from a US retailer, covering 2014 to 2017, with region, category, sales, quantity, discount, and profit.

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## Approach

1. **Cleaned and checked the data:** parsed dates, trimmed text, removed the redundant Row ID, checked for missing values, duplicates, and impossible dates, and created Year, Month, and Profit Margin columns.
2. **Calculated headline KPIs:** sales, profit, margin, orders, customers, and average order value.
3. **Analysed** revenue trends and seasonality, top and loss-making products, categories and sub-categories, regions and states, discounting, and customer segments.
4. **Wrote insights and recommendations** that answer the four business questions.

## Key findings

- Total sales were **$2,297,201** with a profit of **$286,397** (a **12.5%** margin).
- Sales grew about **51%** from 2014 ($484,247) to 2017 ($733,215). November is the strongest month.
- **Technology** is the most profitable category ($145,455, about half of all profit).
- The **West** is the highest-selling region ($725,458). The **Central** region has the lowest margin (7.9%).
- **Tables, Bookcases, and Supplies** are loss-making sub-categories.
- Of 1,166 order lines discounted by more than 30%, **1,140 (about 98%) lost money**.

## Recommendations

1. Control deep discounting with an approval step above 20-30%.
2. Fix pricing and discounting on Tables, Bookcases, and Supplies.
3. Protect and grow the Technology category.
4. Investigate why the Central region's margin is below average.
5. Prepare stock, staffing, and marketing for the November peak.
6. Track profit margin next to sales to make sure growth stays profitable.

The full analysis and detailed recommendations are in the notebook.

## Charts

![Monthly sales](charts/01_monthly_sales.png)
![Profit by sub-category](charts/07_subcategory_profit.png)
![Sales and profit by region](charts/08_region.png)
![Profit margin by discount level](charts/11_discount_margin.png)

All charts are in the [`charts`](charts) folder.

## Repository contents

| File | Description |
| --- | --- |
| `Business_Sales_Report.pdf` | Client-ready report: charts, insights, and recommendations (no code) |
| `Business_Sales_Report.html` | The same report as a web page |
| `Business_Sales_Performance_Analytics.ipynb` | Full analysis with code, charts, insights, and recommendations |
| `Sample - Superstore.csv` | Original dataset |
| `superstore_cleaned.csv` | Cleaned dataset produced by the notebook |
| `charts/` | Charts exported from the notebook |

## How to run

```
python -m pip install pandas numpy matplotlib seaborn jupyter
python -m jupyter notebook
```

Open `Business_Sales_Performance_Analytics.ipynb` and choose **Run All Cells**.

## Limitations

The data covers one retailer from 2014 to 2017. The discount finding shows a strong association with losses, not proof of cause, so a controlled pilot would confirm the effect before changing policy company-wide.