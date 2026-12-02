# Sample Superstore – Power BI Sales Dashboard

An interactive Power BI dashboard built on the **Sample Superstore** dataset to analyse sales, profit, quantity and profit margin across product categories, regions and customer segments.

## Dashboard Overview

**KPI cards**
- Total Sales
- Total Profit
- Total Quantity
- Profit Margin (calculated measure)

**Visuals**
| Visual | Fields |
|---|---|
| Column chart | Sales by Sub-Category |
| Donut chart | Sales by Category |
| Column chart | Sales by Region |
| Line & clustered column combo | Sales and Profit by Sub-Category |

**Slicers (filters):** Region, Category, Segment

## Repository Structure

```
powerbi-superstore-dashboard/
├── report/
│   └── SampleSuperstore.pbix    # Power BI report file
├── assets/images/               # Images/logos used in the report
├── data/                        # Place the source dataset here (Sample - Superstore.csv/xlsx)
├── docs/                        # Screenshots of the dashboard
├── .gitignore
├── .gitattributes
└── README.md
```

## How to Open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Clone this repo: `git clone https://github.com/<username>/powerbi-superstore-dashboard.git`
3. Open `report/SampleSuperstore.pbix`.
4. If prompted, refresh data or point the data source to the file in `data/`.

## Tools Used
- Microsoft Power BI Desktop
- DAX (Profit Margin measure)
- Dataset: Sample Superstore

## Key Insights
_Add 3–5 findings here after reviewing the dashboard, for example: top-selling category, most profitable region, sub-categories with negative profit._

## Screenshots
_Add a screenshot of the dashboard to `docs/` and link it here:_

`![Dashboard](docs/dashboard.png)`

## Author
Your Name – your.email@example.com
