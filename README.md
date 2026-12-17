# Supply_chain_and_Inventory_Intelligence.
# Supply Chain and Inventory Intelligence

An end-to-end analytics project on sales, purchases, inventory, suppliers and warehouses, built with SQL Server and Power BI.

![Dashboard](Screenshots/dashboard_overview.png)

## Project Overview
A star-schema database (4 dimension and 3 fact tables) feeds a one-page interactive Power BI dashboard covering January 2025 to December 2026.

## Business Problem
Stock ties up cash, while running low risks lost sales. Managers need one view of where inventory value sits, which items need reordering and how suppliers compare.

## Objectives
- Measure inventory value by warehouse, category and product
- Find stockouts and items at or below reorder level
- Compare suppliers on spend, lead time and rating
- Track sales, profit and purchase trends

## Tools and Technologies
SQL Server Express (storage and analysis), Power BI Desktop (modelling and visuals), Power Query (data import), DAX (measures).

## Dataset
Sample data for portfolio use: 72 products, 25 suppliers, 13 warehouses, 12,000 sales rows, 6,000 purchase rows and 22,464 inventory snapshot rows. See [data dictionary](Dataset/data_dictionary.md).

## Data Preparation and Quality Checks
- No missing values in any table, and no duplicate IDs (first column of each table)
- Closing stock reconciles with its movement columns in every inventory row
- Tables loaded through Power Query and related on product, supplier, warehouse and date keys

**Known limitation:** quantities in `FactInventory` do not match the other fact tables (933,000 units sold in snapshots against 54,006 in `FactSales`). Inventory and transaction metrics should be read separately.

## SQL Analysis
[Analysis queries](SQL/02_analysis_queries.sql) use joins, aggregations, CTEs and the `RANK` and `LAG` window functions.

## Power BI Dashboard
- Slicers: year, supplier, category, product, warehouse, stock status
- KPI cards: inventory value, stockout products, purchase cost, total products, average lead time, inventory turnover
- Selectable KPI trend, sales vs inventory, warehouse and category breakdowns, top 10 products, supplier table

Key DAX: inventory value uses only the latest snapshot; turnover is total cost divided by average monthly inventory value.

## Key Insights
1. Inventory value is **25.26M** at the latest snapshot (1 December 2026).
2. No product is at zero stock, but **383 of 936 product-warehouse combinations (41%)** are at or below reorder level.
3. Electronics holds the most inventory value (6.04M, 23.9%) and has a 28.5% margin. Sports earns the most profit (1.31M) at the highest margin, 35.1%.
4. Sales grew about 2.2%, from 8.35M in 2025 to 8.53M in 2026.
5. Purchases (82.26M) are about 7 times the cost of goods sold (11.65M) over the two years, which points to overbuying or a data gap.
6. Turnover of 0.45 covers two years, roughly 0.23 a year.
7. Suppliers with lead times of 15 days or more account for 26.04M of purchase spend.

## Business Recommendations
- Review the 383 low-stock combinations first, starting with the largest shortfalls.
- Reconcile purchase records against stock movements before changing order volumes.
- Reduce repeat buying of slow-moving, high-value stock.
- Set earlier reorder points for long-lead-time suppliers.
- Protect availability of Sports products, the largest profit source.

## Project Files
| Folder | Contents |
|---|---|
| `Dataset/` | Data dictionary |
| `SQL/` | Database script and analysis queries |
| `PowerBI/` | Dashboard file (.pbix) |
| `Screenshots/` | Dashboard preview |

## How to Run
1. Download or clone this repository.
2. In SSMS, run `SQL/01_create_and_load_inventory_db.sql` ; it creates and loads `InventoryDB` (run once).
3. Run `SQL/02_analysis_queries.sql`.
4. Open `PowerBI/supply_chain_inventory.pbix`.
5. In **Transform data > Data source settings**, set your server name and the database `InventoryDB`.
6. Click **Refresh**.

## Author 
Sakshi Indurkar
[connect with me on LinkeDIn](https://www.linkedin.com/in/sakshiindurkar/)

## Author
[Your Name] | [LinkedIn URL]
