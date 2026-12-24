# StayNest – Delta Lake & Lakehouse Engineering

## Project Overview

This project implements a lakehouse architecture for StayNest, a hotel booking platform, using Databricks, PySpark, Spark SQL and Delta Lake.

Completed as part of Session 7 of the Codebasics Data Engineering Bootcamp.

## Technologies Used

- Databricks Free Edition
- PySpark
- Spark SQL
- Delta Lake
- Unity Catalog
- Medallion Architecture

## Implementation

- Broadcast joins and physical execution plan analysis.
- Managed Delta tables and transaction history.
- Time Travel and RESTORE.
- File compaction using OPTIMIZE.
- Data skipping using ZORDER.
- Bronze, Silver and Gold layer implementation.
- Incremental data loading using MERGE.

## Medallion Architecture

| Layer | Table | Purpose |
|---|---|---|
| Bronze | bronze_bookings | Preserve 12,000 raw booking records with ingestion timestamps. |
| Silver | silver_bookings | Filter completed bookings and enrich them with hotel attributes. |
| Gold | gold_city_revenue | Aggregate booking counts and revenue by city. |

## Incremental Loading

The MERGE operation processes an incoming batch of 200 records, consisting of 150 existing bookings and 50 new bookings.

The expected target row count increases from 12,000 to 12,050 without duplicating existing booking IDs.

## Key Learnings

- Delta Lake transaction management and historical data recovery.
- Query optimisation and efficient file organisation.
- Layered data architecture and business-ready transformations.
- Incremental processing and idempotent data loading.

## Author

Bhavisha Merchant
