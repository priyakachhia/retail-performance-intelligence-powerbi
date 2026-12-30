# Retail Performance Intelligence

**Interactive Retail Sales & Profitability Analytics | Power BI · MySQL · DAX**

An end-to-end business intelligence project that transforms synthetic retail transaction data into interactive reporting for sales performance, product profitability, and store/channel analysis. Developed as a **standalone Power BI portfolio project** and as the analytics foundation for a separate AI-assisted Retail Decision Support System.

> **Data disclosure:** This project uses synthetic, historical retail transactions—not live company results. Figures below refer to the selected **January 2023–December 2025** reporting period unless otherwise stated. Monetary amounts are presented in the dataset's reporting units; a currency symbol is intentionally omitted pending verification of the source's reporting-currency convention.

## Dashboard preview

### 1. Executive Overview


![Executive Overview](screenshots/executive-overview.png)

A consolidated management view of net sales, total orders, gross profit, weighted gross margin, monthly sales/profit trends, and year-over-year sales growth.

### 2. Product Profitability Intelligence

![Product Profitability Intelligence](screenshots/product-profitability.png)

A product-level investigation workspace for top-selling products, gross margin by category, category-relative margin gaps, and candidates for profitability review.

### 3. Store & Channel Performance

![Store & Channel Performance](screenshots/store-channel-performance.png)

Comparison of online and physical sales, channel margins, country-level physical sales, high-performing stores, and store-level profitability.

## Key results

| Metric | Selected period (Jan 2023–Dec 2025) |
|---|---:|
| Net sales | 104.75M |
| Total orders | 50,753 |
| Gross profit | 58.58M |
| Weighted gross margin | 55.92% |
| Products flagged for profitability review | 391 |
| Net sales associated with flagged products | 10.12M |

*Values are rounded as shown in the report. Sales associated with flagged products are **not** lost revenue, estimated savings, or a quantified profit opportunity.*

Other observations: during the selected period, online net sales exceed physical-store net sales, while the two channels have similar gross margins. The United States contributes the most physical-store sales, and Contoso Store Connecticut leads the physical-store revenue ranking.

## Business questions addressed

- How are revenue and gross profit changing over time?
- Which months show the strongest growth or decline versus the same month last year?
- Which products generate the most sales, and which categories have stronger margins?
- Which products underperform their category benchmark by a material margin gap?
- How do online and physical stores compare in revenue and profitability?
- Which countries and physical-store locations contribute most to sales?

## Decision-support methodology

The product profitability analysis uses **gross profit margin** computed as total gross profit divided by total net sales, rather than a simple average of percentages.

For each product, **margin gap (percentage points)** is:

`(Product Gross Margin − Category Benchmark Gross Margin) × 100`

The category benchmark is recalculated in the current reporting period, with the individual product filters removed. An initial management-review rule flags a product when **both** conditions hold:

1. **Units sold ≥ 30** within the selected period; and
2. **Margin gap ≤ −10 percentage points** relative to its category benchmark.

These are exploratory screening thresholds, not validated pricing rules. A flagged item is a candidate for investigation and need not be unprofitable. The report also displays net sales associated with those products to help assess commercial significance.

## Data and architecture

```text
Synthetic retail transactions (historical data)
                |
                v
      MySQL retail_dss database
                |
                v
    Reusable SQL analytical views
       |                    |
       v                    v
vw_monthly_sales_growth   vw_sales_detail
       |                    |
       +---------+----------+
                 v
         Power BI + DAX
                 v
       3 interactive report pages
```

The underlying historical dataset spans **May 2016–December 2025**. In the full underlying MySQL analysis, the sales-detail view reconciles to approximately **223,974 order lines** and **93,470 distinct orders**. The report primarily uses the `vw_monthly_sales_growth` and `vw_sales_detail` views, with DAX measures for weighted margins, benchmark comparisons, flagged products, and flagged-product net sales.

**Tools:** MySQL, SQL, Microsoft Power BI Desktop, Power Query/Power BI semantic model, and DAX.

## Repository structure

```text
retail-performance-intelligence-powerbi/
├── README.md
├── .gitignore
├── docs/
│   ├── POWER_BI_MEASURES.md
│   └── PUBLICATION_CHECKLIST.md
├── powerbi/
│   └── Retail_Performance_Intelligence.pbix
└── assets/
    └── screenshots/
        ├── executive-overview.png
        ├── product-profitability.png
        └── store-channel-performance.png
```

For a readable description of the DAX methodology, see [Core DAX measures](docs/POWER_BI_MEASURES.md). For checks before making the repository public, see the [Publication checklist](docs/PUBLICATION_CHECKLIST.md).

## How to explore the report

1. Download [`Retail_Performance_Intelligence.pbix`](powerbi/Retail_Performance_Intelligence.pbix).
2. Open it in **Microsoft Power BI Desktop**.
3. Use the reporting-period slicer on each page to explore different years and date ranges.
4. Hover over charts for detailed values and use the table sorting/filtering controls for product and store analysis.

This repository contains a **Power BI Desktop report**, not a hosted live web application. A `.pbix` file does not become interactive in GitHub's browser preview. Opening the report's cached data is different from refreshing it: **refresh requires a compatible MySQL database, the SQL views, an appropriate connector, and user-provided credentials**. Local MySQL connection settings may need to be changed on a different computer.

## Scope and limitations

- The data is **synthetic**, and results should not be represented as actual commercial performance.
- Historical dates were retained rather than shifted to appear more recent.
- The 30-unit / −10-pp thresholds are **illustrative management-review rules** and are not causally validated recommendations.
- The report describes and prioritizes possible profitability issues; it does **not** claim to contain generative AI.
- Data origin, licensing, distribution permissions, and any embedded connection metadata should be reviewed before publishing the `.pbix` publicly.
- Supporting database creation/import scripts and the complete SQL view definitions are maintained separately and can be added to this repository once reviewed for publication.

## Related project

The planned **Retail Performance & AI Decision Intelligence** web application extends this analytics foundation using ASP.NET Core, Chart.js, and AI-assisted explanations of grounded business alerts. That larger application is a separate, in-progress project—not a feature claimed by this Power BI report.

---

*Portfolio project | Built with synthetic retail data for analytics and decision-support demonstration.*


## Dataset Source and License

The original copyright and license notice is retained in [SQLBI-MIT-LICENSE.txt](SQLBI-MIT-LICENSE.txt).

Official source:
https://github.com/sql-bi/Contoso-Data-Generator-V2-Data

Dataset release:
https://github.com/sql-bi/Contoso-Data-Generator-V2-Data/releases

License: MIT License
Copyright (c) 2024 SQLBI

The original copyright and license notice is
retained in licenses/SQLBI-MIT-LICENSE.txt.

The dataset was transformed and analyzed using
MySQL, SQL, DAX, and Microsoft Power BI.

This is an independent educational and
portfolio project.

