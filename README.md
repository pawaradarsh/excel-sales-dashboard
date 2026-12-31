# Superstore Sales Performance Dashboard – Excel

## Project Overview

An interactive Excel dashboard analysing four years (2014 to 2017) of Superstore retail sales, with Pivot Tables, Pivot Charts and slicers.

## Business Problem

A sales manager needs to see how sales and profit change over time, which categories and regions perform well, and where money is being lost.

## Dataset

| Item | Detail |
|---|---|
| Source | Superstore sample retail dataset |
| Size | 9,994 order lines, 5,009 unique orders, 21 original columns |
| Coverage | 2014 to 2017, 4 regions, 49 states |

## Tools and Technologies

Microsoft Excel: formulas (`IF`, `DATE`, `YEAR`, `TEXT`, `IFERROR`), Pivot Tables, Pivot Charts, slicers, report connections.

## Workflow

1. Kept the imported data in a separate sheet.
2. Cleaned the data and added calculated columns.
3. Built Pivot Tables and Pivot Charts.
4. Connected them to slicers on a dashboard.

## Data Cleaning and Preparation

- The imported data had mixed text and date values, with day and month swapped in many order dates. Dates were corrected in the cleaned sheet.
- Added `Delivery Days`, `Order Year`, `Order Month` and `Profit Margin`.
- Kept loss-making lines, as negative profit is valid business data.

## Analysis

The dashboard shows KPI cards, the yearly sales and profit trend, region and category performance, category and sub-category performance, and the top 10 products. Slicers filter by Year, Region, Category, Segment and Ship Mode.

## Key Business Insights

| Metric | Value |
|---|---:|
| Total sales | $2.30M |
| Total profit | $286K |
| Profit margin | 12.47% |
| Average order value | $458.61 |

- **Growth:** sales fell slightly in 2015, then rose to $733K in 2017. Profit grew from $50K in 2014 to $93K in 2017.
- **Loss area:** Tables lost $17.7K. Their average discount (26%) is well above the overall average (16%).
- **Regions:** West and East lead. Central has the lowest profit ($40K), although its sales are higher than South.
- **Delivery:** Standard Class is used most and takes the longest (about 5 days on average).

## Business Recommendations

1. Review discounts on Tables.
2. Study why Central earns less profit on its sales.
3. Track profit margin along with sales.

## Dashboard Preview

![KPIs, trend, regions and top products](images/dashboard_1.png)

![Category and sub-category performance](images/dashboard_2.png)

## Project Folder Structure

```text
├── excel       Excel dashboard workbook
├── images      Dashboard screenshots
└── README.md
```

## Limitations

- This is sample data, so the results do not describe a real company.
- The patterns do not prove cause.

## Conclusion

Sales and profit both grew over the period, but some products and regions earn much less. Discounting on Tables is the clearest area to review.
