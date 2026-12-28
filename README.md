# Sales Performance Dashboard: 96 Excel files, one report (Power BI)

An automated Power BI sales dashboard. Four regions send one Excel export every month. Power Query combines **all 96 files** into one model, and the report compares sales with last year and with target, shows margin and discounts, and highlights the best months, regions, stores and channels. Drop next month's files into the region folders, press **Refresh**, and the whole report updates.

> **All data in this repository is invented demo data.** The company, stores, products and amounts are fictional.

![Sales 2026 dashboard, full year](images/01_overview_FY2026.png)

## The problem

Many companies get sales reports from each branch as separate Excel files. Every month someone copies them into one big workbook, fixes the formulas, compares with last year and with the plan, and builds the charts again. It takes hours, mistakes slip in, and it is hard to see **where the growth comes from and where the plan is missed**.

## The solution

- Each region has its own folder with one Excel file per month (`Sales_North_2026-01.xlsx`, ...). Power Query reads every file in every subfolder and combines them automatically.
- A product list adds category and unit cost, and a target file adds the monthly plan for each region.
- DAX measures calculate net sales, last year, target, variance, gross margin, discounts, orders and average order value, and the change vs last year for each of them.
- One page answers the main questions: are we above plan, which months and regions drive the year, how much do discounts cost, and which products grow or shrink.

## Result

Full year 2026 (demo data):

- **Net sales:** $17.05M, **+13.1% vs 2025** and **+3.4% above target**.
- **Gross margin:** 35.1% (+0.3 pp). **Orders:** 37,867 (+17.3%). **Average order:** $450 (−3.6%).
- **Discounts:** $1.46M, or 7.9% of list price. November (Black Friday) has the deepest discounts and the lowest margin.
- **Target by region:** North, South and West beat the plan; **East missed it by $173K (−4.1%)**.
- **Products:** Tower Fan, the biggest seller, is down 9% vs 2025, while coffee and cleaning products grow fast.

## Features

- Filters by region, channel, category and month
- Four KPI cards, each with a 12-month column chart (best month in red) and a top-3 list with change vs last year
- Selecting a month keeps all 12 months on the charts and marks the selected one in red
- Waterfall: list price → discounts → net sales → cost → gross profit
- Actual vs target bars by region, with the region below plan in red
- Scatter chart of products: growth vs margin, bubble size = sales
- Dynamic subtitle that rewrites itself for the current filters
- Light theme with one red accent, from a custom JSON theme file
- Folder auto-refresh: new monthly files are picked up without editing the model

## Screenshots

| East region | November selected |
|---|---|
| ![East](images/02_region_east.png) | ![November](images/03_month_november.png) |

A PDF export is in [docs/Sales_Dashboard.pdf](docs/Sales_Dashboard.pdf). The original design mockup is in [images/mockup.png](images/mockup.png).

## How auto-refresh works

1. `data/exports/` has one subfolder per region (`North`, `South`, `East`, `West`). Each holds one file per month, 24 files from January 2025 to December 2026: order date, order ID, city, channel, product, quantity, price, discount and net sales.
2. `data/Products.xlsx` holds the product list: category, list price and unit cost.
3. `data/Targets_2026.xlsx` holds the monthly sales target for each region.
4. Power Query reads **every file in every region folder**. To add a new month, save the new files into the region folders and press **Refresh** in Power BI Desktop. Nothing else changes.

2025 is loaded so that every number can be compared with last year.

## Tech

- **Power BI Desktop**, saved as a Power BI Project (`.pbip`, text-based format)
- **Power Query (M):** folder connector with subfolders, file combining, data types, data folder parameter
- **DAX:** time intelligence (same period last year), variance to target, margin, discounts, Top N, dynamic titles, conditional colors
- **Data model:** star schema with date, region and product tables, sales facts and targets
- **Excel:** source files

## How to open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
2. Download or clone this repository.
3. Open `powerbi/Sales_2026.pbip` in Power BI Desktop.
4. In Power BI Desktop go to **Transform data → Edit parameters**, set **DataFolder** to the full path of the `data` folder of this repository (no trailing backslash) and press **Refresh**.

## Repository structure

```
sales-performance-powerbi/
├── data/
│   ├── exports/                # 4 region folders, 24 monthly Excel files each (demo data)
│   ├── Products.xlsx           # product list (demo data)
│   └── Targets_2026.xlsx       # monthly target by region (demo data)
├── docs/
│   └── Sales_Dashboard.pdf
├── images/                     # screenshots and design mockup
├── powerbi/                    # Power BI project files (.pbip)
└── README.md
```

## About

Built by a Power BI and Excel automation specialist from Ukraine. I turn manual spreadsheet reports into dashboards that update themselves.
