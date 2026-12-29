# Databricks Orders Pipeline

A daily pipeline that turns messy store orders into a sales report you can
trust. Order files often arrive with duplicates, missing prices, late orders
and corrections. This pipeline cleans them up, sets bad rows aside, and stops
before updating the report if something looks wrong.

## How it works
Raw CSVs → Bronze → Silver → Quality check → Gold

1. **Bronze** loads new files and keeps every row as it arrived.
2. **Silver** keeps one valid, current row per order.
3. **Quality check** stops the job if it finds duplicate orders.
4. **Gold** calculates daily orders and revenue.

Rows that fail validation go to a **quarantine** table with the reason.

## Problems it solves
| Problem | Solution |
|---|---|
| The same order appears twice | Keep only the newest version |
| An order is corrected later | Update the existing row with `MERGE` |
| An order arrives late | Count it on the day it was placed |
| A price or customer is missing | Move the row to quarantine |
| The job runs twice | Skip files that are already loaded |

## Results
From 10 raw rows, the pipeline produced 5 clean orders worth $530 and
quarantined 3 bad rows.

I also added duplicates on purpose to test the quality check. The job failed
as it should, and the report wasn't updated with the wrong total.

## Built with
Databricks, Delta Lake, SQL, Python and Lakeflow Jobs

*Uses synthetic order data.*
