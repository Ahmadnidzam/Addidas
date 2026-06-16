# Cleaned Adidas US Sales Dataset + Tableau Dashboard

A community contribution built on top of the Adidas US Sales dataset in this repository.
It adds a **cleaned, analysis-ready version of the data** and an **interactive Tableau dashboard**
so others can explore the data without repeating the cleaning work.

## Contents

| File | Description |
|------|-------------|
| `adidas_clean.csv` | Cleaned dataset, 9,644 rows × 12 columns (CSV) |
| `adidas_clean.xlsx` | Same cleaned dataset (Excel) |
| `adidas-us-dashboard.twbx` | Packaged Tableau workbook (open with Tableau Public / Desktop) |

## Cleaning Steps

Starting from the original data (~9,648 rows × 13 columns), the following steps were applied:

1. **Numeric normalization** — `Price per Unit`, `Total Sales`, and `Operating Profit` were stored as
   text with `$`, thousands separators, and spaces; converted to pure numeric values.
2. **Margin conversion** — `Operating Margin` converted from percent text (e.g. `50%`) to decimal (`0.5`).
3. **Date standardization** — `Invoice Date` converted from `dd/mm/yyyy` to ISO `yyyy-mm-dd`.
4. **Empty rows removed** — 4 rows with `Units Sold = 0` were dropped.
5. **Dropped `Price per Unit`** — inconsistent on ~40% of rows (`Total Sales` ≠ `Price × Units`,
   off by a factor of 10); removed to avoid misleading analysis.

Result: a clean dataset of **9,644 rows × 12 columns** covering **Jan 2020 – Dec 2021**.

### Columns

`Retailer`, `Retailer ID`, `Invoice Date`, `Region`, `State`, `City`, `Product`,
`Units Sold`, `Total Sales`, `Operating Profit`, `Operating Margin`, `Sales Method`.

## Tableau Dashboard

The `.twbx` is a self-contained interactive dashboard with:

- **8 visualizations** — KPI tiles, monthly trend line, filled map by state, retailer bar chart,
  product treemap, sales-channel donut, margin-leak scatter, and a product × region heatmap.
- **6 calculated fields** — Profit Ratio, Year, Month, Profit per Unit, Selected Metric, Margin vs Target.
- **2 parameters** — metric selector (Sales / Profit / Units) and a margin target.
- **Interactive filters** — Region, Retailer, Sales Method, Product, date range, and a map action filter.

Live version: https://public.tableau.com/app/profile/ahmad.nidzom/viz/Tubes_visdat_kel9/Dashboard1

### Key insights (2020–2021)

- Total sales ≈ **$899.9M**, operating profit ≈ **$332.1M**, overall margin ≈ **36.9%**.
- Highest revenue does not equal highest margin — the **West** region leads sales but has the
  lowest margin (33.2%).
- The **Online** channel has the best margin and grew sharply (2.5% of sales in 2020 → 33.9% in 2021).
- **Men's Street Footwear** is the most consistent top contributor.

## Credit

Original dataset by the repository owner ([Mayankvlog/Addidas](https://github.com/Mayankvlog/Addidas)).
Cleaning and dashboard contributed by the community for general/public use.
