# Core DAX measures

These measures are documented from the project-building workflow. If a table is named differently after importing the report, update references to match the model. These examples describe the methodology; the `.pbix` is the authoritative report artifact.

## Weighted gross profit margin

```dax
Product Gross Margin % =
DIVIDE(
    SUM('retail_dss vw_sales_detail'[LineGrossProfit]),
    SUM('retail_dss vw_sales_detail'[LineNetSales])
)
```

This is a ratio of sums, **not** the arithmetic average of item margins. Format as Percentage with two decimal places.

## Category benchmark

```dax
Category Benchmark Margin % =
CALCULATE(
    [Product Gross Margin %],
    REMOVEFILTERS('retail_dss vw_sales_detail'[ProductName]),
    REMOVEFILTERS('retail_dss vw_sales_detail'[ProductKey])
)
```

The category/date context remains while individual product filters are removed. The benchmark is designed for a product-within-category comparison.

## Margin gap in percentage points

```dax
Margin Gap (pp) =
(
    [Product Gross Margin %] - [Category Benchmark Margin %]
) * 100
```

Format as a decimal number with two places, not as Power BI's Percentage type.

## Units sold

```dax
Units Sold = SUM('retail_dss vw_sales_detail'[Quantity])
```

## Flagged product count

```dax
Flagged Products =
VAR ProductSummary =
    SUMMARIZE(
        'retail_dss vw_sales_detail',
        'retail_dss vw_sales_detail'[ProductKey],
        'retail_dss vw_sales_detail'[ProductName],
        'retail_dss vw_sales_detail'[CategoryName]
    )
RETURN
COUNTROWS(
    FILTER(
        ProductSummary,
        [Units Sold] >= 30 && [Margin Gap (pp)] <= -10
    )
)
```

## Flagged product net sales

```dax
Flagged Product Net Sales =
VAR FlaggedProductList =
    FILTER(
        SUMMARIZE(
            'retail_dss vw_sales_detail',
            'retail_dss vw_sales_detail'[ProductKey],
            'retail_dss vw_sales_detail'[ProductName],
            'retail_dss vw_sales_detail'[CategoryName]
        ),
        [Units Sold] >= 30 && [Margin Gap (pp)] <= -10
    )
RETURN
SUMX(
    FlaggedProductList,
    CALCULATE(SUM('retail_dss vw_sales_detail'[LineNetSales]))
)
```

**Business caveat:** Sales associated with flagged items are *not* lost sales, avoidable cost, or expected savings. The alert is an investigation trigger.
