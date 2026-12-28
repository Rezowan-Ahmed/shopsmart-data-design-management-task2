# ShopSmart Online Ltd: Task 2 SQL Appendix

This repository contains the PostgreSQL SQL scripts developed for Task 2 of the Data Design Management assessment, using fictional, synthetic e-commerce data. No real customer information is included.

## Files

- **ShopSmart_Task2_Complete.sql**: complete SQL script in 16 sections. It contains nine table definitions, synthetic data, integrity constraints, five business-analysis queries (with a revised Query 5), two materialized-view transformations, normalisation tests, indexing tests, a scaled benchmark and cross-checks of the Task 3 results.
- **ShopSmart_Task2_Verification_Checks.sql**: read-only queries that check record counts, order and payment reconciliation, stock alerts and the materialized views.

## Requirements

- PostgreSQL 18
- pgAdmin 4 or another PostgreSQL-compatible SQL client

## How to Run (pgAdmin 4)

**Do not run the whole file at once.** Section 13 is a benchmark that must run in its own database, so the script is run in two parts.

1. Create a new, empty database, for example `shopsmart_db`.
2. Right-click the new database and select **Query Tool**.
3. Run `SELECT current_database();` to confirm the correct database is selected.
4. Open `ShopSmart_Task2_Complete.sql`.
5. Select lines 1 to 1072 (Sections 01 to 12) and press **F5**.
6. Select line 1260 to the end (Sections 14 to 16) and press **F5**.
7. Open `ShopSmart_Task2_Verification_Checks.sql` in a new Query Tool tab on the same database and run the queries.
8. Refresh **Schemas > public > Tables** and **Materialized Views** to inspect the objects.

pgAdmin shows only the last result when several queries run together. To see an individual output, select that query and press F5.

### Optional: Section 13 benchmark (500,000 orders)

1. Create a separate, empty database named exactly `shopsmart_perf`.
2. In that database, run the `CREATE TABLE` statements in Section 01 (parts A and B) without the `INSERT` statements.
3. Run Section 13, Step 1, to load the data.
4. Run `VACUUM ANALYZE;` on its own.
5. Run Section 13, Step 2, to produce the timing table shown on slide 20. Timings differ between computers.

## Expected Database Records

| Table | Records |
|---|---|
| Customers | 30 |
| Categories | 30 |
| Suppliers | 30 |
| Employees | 30 |
| Products | 60 |
| Inventory | 60 |
| Orders | 120 |
| Order Items | 300 |
| Payments | 120 |
| **Total** | **780** |

## SQL Verification Results

- 120 orders with no missing order items or payments.
- Zero payment amount mismatches.
- 60 active products with corresponding inventory records.
- 30 suppliers, each assigned two products (Section 16 of the complete script).
- 24 products at or below their reorder level, representing 40% of active products.
- Zero products completely out of stock.
- The inventory category materialized view reports 24 reorder alerts, matching the original inventory table.

The inventory and supplier results agree with the figures presented in Task 2, slides 16, 17 and 19.

## Limitations

The database contains fictional synthetic records created for academic demonstration. The results illustrate database design, SQL analysis and data transformation techniques and should not be interpreted as actual business performance.

Materialized views store aggregated results and must be refreshed if the underlying data changes.
