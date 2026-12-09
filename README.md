# Superstore Sales Analytics - Power BI Dashboard

A six-page Power BI report built on a star-schema semantic model of the Superstore sales dataset (orders from January 2014 to December 2017). It covers sales, profit and loss analysis, customers, products and shipping.

The project is saved in the **Power BI Project (PBIP)** format, so the model (TMDL) and the report (PBIR) are plain text files that work well with Git.

## Dashboard preview

![Executive Overview](docs/screenshots/01-executive-overview.png)

<details>
<summary>Show the other five pages</summary>

![Sales Analysis](docs/screenshots/02-sales-analysis.png)
![Profit Analysis](docs/screenshots/03-profit-analysis.png)
![Customer Analysis](docs/screenshots/04-customer-analysis.png)
![Product Analysis](docs/screenshots/05-product-analysis.png)
![Shipping and Fulfilment](docs/screenshots/06-shipping-fulfilment.png)

</details>

> These images are a static preview, redrawn with Python from the same data and measure definitions. They are not screenshots from Power BI, so some visuals look simpler than in the report. The same pages are in [`docs/Dashboard_Preview_static.pdf`](docs/Dashboard_Preview_static.pdf).

## Business questions

1. How are sales and profit developing over time, and how fast are they growing?
2. Which categories, regions and segments drive sales, and which drive profit?
3. Where is the business losing money (products, sub-categories, discount levels)?
4. Who are the customers, and how profitable are they?
5. How fast are orders shipped, and does the ship mode matter?

## Report pages

| # | Page | What it answers |
|---|---|---|
| 1 | Executive Overview | Headline KPIs, monthly trend, margin by category, sales by region and segment |
| 2 | Sales Analysis | Sales vs prior year, YoY growth by year, top sub-categories and states, sales by weekday |
| 3 | Profit Analysis | Profit drivers and a dedicated loss analysis: Bottom 10 products, loss-making sub-categories, profit by discount level |
| 4 | Customer Analysis | Top customers, customers by segment and region, customer profitability, sales vs profit |
| 5 | Product Analysis | Sales by category and sub-category, top products, sub-category margin |
| 6 | Shipping & Fulfilment | Average ship days, ship-mode mix and margin, ship days by month and region |

Every page has the same navigation sidebar and four synchronised slicers (Year, Category, Region, Segment).

## Selected findings (all data, no filters)

| Metric | Value |
|---|---|
| Sales | $2,297,200.86 |
| Profit | $286,397.02 (margin 12.5%) |
| Orders / customers | 5,009 / 793 |
| Sales growth | 2015 -2.8%, 2016 +29.5%, 2017 +20.4% |
| Margin by category | Technology 17.4%, Office Supplies 17.0%, Furniture 2.5% |
| Loss-making lines | 1,871 (18.7% of lines), total loss $156,131.29 |
| Loss-making sub-categories | Tables, Bookcases, Supplies |
| Loss-making products | 304 products, net -$77,092.02 |
| Average ship time | 3.96 days (Same Day 0.04, First Class 2.18, Second Class 3.24, Standard Class 5.01) |

## Data model

Star schema with one fact table and five dimensions:

```
Dim_Customer ─┐
Dim_Product  ─┤
Dim_Geography ┼── Fact_Sales ──┬── Dim_Date (order date, active)
Dim_ShipMode ─┘                └── Dim_Date (ship date, inactive)
```

- `Fact_Sales`: 9,994 order lines (sales, quantity, discount, profit).
- `Dim_Date` is marked as the date table (2014-2018). Ship date uses an inactive relationship, activated in DAX with `USERELATIONSHIP`.
- `_Measures` holds 22 measures in five folders: Sales, Profit, Time Intelligence, Fulfilment, Loss Analysis.

### Measures

| Folder | Measures |
|---|---|
| Sales | Total Sales, Total Quantity, Total Orders, Total Order Lines, Total Customers, Average Order Value, Sales by Ship Date |
| Profit | Total Profit, Profit Margin %, Average Discount % |
| Time Intelligence | Sales PY, Sales YoY %, Profit PY, Profit YoY % |
| Fulfilment | Average Ship Days |
| Loss Analysis | Loss-Making Lines, Loss Rate %, Total Loss, Sales on Loss-Making Lines, Loss-Making Products, Loss-Making Sub-Categories, Net Loss of Loss-Making Products |

`Sales YoY %` and `Profit YoY %` return blank when the selected period has no sales or profit, instead of showing -100%.

## Data preparation notes

- Source: the Superstore star-schema workbook, exported to six CSV files in [`data/Superstore_CSV`](data/Superstore_CSV).
- Postal Code is converted to text and zero-padded to five digits (some New England and New Jersey codes lost a leading zero).
- Three product names with extra spaces are trimmed in Power Query.
- Row ID 3407 duplicates row 3406. It is kept on purpose.
- Loss-making rows stay in all profit calculations.
- No orders were placed in 2018. The Year slicer lists 2018 because the date table covers it (42 lines shipped in January 2018), so selecting 2018 shows blank order-based results.
- Average Discount % is a simple average of line-level discounts, not weighted by sales.

## How to open the project

Requires **Power BI Desktop** (Windows).

1. Download or clone this repository. Keep the `Sales-analutic.Report` and `Sales-analutic.SemanticModel` folders next to each other.
2. Copy `data/Superstore_CSV` to a folder on your computer, for example `C:\Data\Superstore_CSV`.
3. Open `Sales-analutic.pbip` in Power BI Desktop.
4. In **Transform data > Edit parameters**, set `CsvFolderPath` to the folder from step 2 (folder only, no trailing backslash).
5. Click **Refresh**. If the machine has little memory, pause visuals first (Optimize > Pause visuals), refresh, then resume.

The model also keeps an `ExcelFilePath` parameter that is no longer used by the queries.

## Repository structure

```
Sales-analutic.pbip              Power BI Project file
Sales-analutic.Report/           report pages and visuals (PBIR)
Sales-analutic.SemanticModel/    tables, relationships and measures (TMDL)
data/Superstore_CSV/             source data (6 CSV files)
docs/Dashboard_Preview_static.pdf
docs/screenshots/                six preview images
```

## Tools

Power BI Desktop, DAX, Power Query (M), TMDL/PBIR, Python (pandas) for data checks.

## Author

Arwa Yousif - data analyst. GitHub: [arwa222786](https://github.com/arwa222786)
