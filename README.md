# Global Trade Performance Dashboard | Excel

An interactive one-page Excel dashboard on 500 orders across 6 regions, from January 2024 to May 2025.

**Tools:** Excel (PivotTables, PivotCharts, Slicers, XLOOKUP, INDEX-MATCH, VLOOKUP, SUMIFS)

![Global Trade dashboard](screenshots/dashboard.png)

## Key findings

- **Totals:** $474.7K in sales and $133.6K in profit, with a 27% average profit margin.
- **Region:** Asia has the highest sales ($171.2K), followed by Europe ($115.2K).
- **Product:** Denim Jacket is the top product by both sales and profit.
- **Category:** Home Decor has the largest share of sales (about 27%).

## How it was built

1. **Cleaning:** used TRIM, PROPER, DATEVALUE and text formulas to clean names, countries and dates.
2. **Combining data:** used XLOOKUP, INDEX-MATCH and VLOOKUP to add product costs, suppliers and region names from separate files.
3. **Analysis:** calculated cost of goods sold and profit margin, and summarised results with SUMIFS and PivotTables.
4. **Dashboard:** added KPI cards, PivotCharts, and slicers for region, order priority, category and month.

## Note

January to May appear in two years (2024 and 2025), so their monthly totals are not directly comparable with the other months.

## Data

Practice dataset from my course. `Global_Trade_Dashboard.xlsx` contains the raw and cleaned data. Keep the three lookup files in the same folder so its formulas can find them. Open `Performance_Data.xlsx` before recalculating, otherwise the regional totals in `Summary_Tables` show `#VALUE!`.

## Author

Rekha S C | [LinkedIn](https://www.linkedin.com/in/rekha-s-c-406084388/) | [GitHub](https://github.com/Rekha-SC) | [Medium](https://medium.com/@rekharaju1016)
