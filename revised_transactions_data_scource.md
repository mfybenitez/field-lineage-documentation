# `analytics.transactions_data_source` Field Lineage — By Field

This document maps all **128 fields** in `analytics.transactions_data_source` across:

```text
MSSQL -> raw_import_cache -> warehouse_loader -> public -> analytics
```

## Conventions

- **Transform tags** in **Logic Explanation** describe the row-level operation:
  - `[passthrough]` — carries a value forward without changing it.
  - `[rename/cast]` — renames a value, converts its data type, or both.
  - `[lookup]` — gets a value by matching a key to a lookup table or dimension.
  - `[derived]` — calculates a value from one or more inputs.
  - `[aggregate]` — combines multiple rows into a summarized result, such as a sum or count.
  - `[conditional]` — chooses or adjusts a value based on a condition, such as a `CASE` rule.
  - Tags can be combined when a transformation does more than one of these things.
- Each field is listed separately in ordinal order. Diagrams show permanent tables involved in that field’s flow; dimension tables are omitted from the diagram and documented in Notes. For dimension-backed fields, the raw value source and the fact table joined to the dimension are shown.
- When a dimension is joined to a fact table, or to `warehouse_loader.fact_transaction_base`, that table's lineage row uses the dimension's column name (for example `affiliate_name` on `public.fact_transaction`). This shows where the dimension value enters the flow; the column is not necessarily stored in that table. The dimension itself is named in Notes.
- Temporary tables, including `#` tables, are documented in Notes only and excluded from the permanent flow diagram and lineage table.
- Primary sources are listed before fallbacks. A fallback is identified in Notes when applicable.
- If a value passes unchanged from the preceding stage, its Source cell keeps the preceding stage’s Source label.
- The collapsible table for each field lists: Redshift Table, Table Grain, Column Name, Data Type, Description, Example Value, Source, GitHub Link, and Logic Explanation.
- **Source** describes the origin or classification of the row’s data:
  - `Backend` — data from Fandango ticketing/backend systems.
  - `Third-party` — data supplied by an external provider or feed.
  - `ETL` — data populated or staged by a data pipeline.
  - `Derived` — data calculated or combined from other inputs.
  - Combined labels indicate mixed origins or processing. A blank Source cell means no source classification is specified.

## Fields

## 001. `transaction_guid`

```mermaid
flowchart TB
  n0["`raw_import_cache.transaction`"]
  n1["`warehouse_loader.fact_transaction_base`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

<details>
<summary>Lineage table for transaction_guid</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transaction` | 1 row / transaction_guid | transaction_guid | char(37) | Transaction identifier | — | Backend | [#L2](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L2); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] Extracts `Transaction_GUID` from MSSQL `tblTransaction`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_guid | varchar(36) | Transaction key | — | Backend | [#L118](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L118) | [passthrough] Copies `transaction_guid` from `raw_import_cache.transaction`; the base load excludes Subscription Purchase. |
| `public.fact_transaction` | 1 row / transaction_guid | transaction_guid | varchar(36) | Transaction identifier | — | Backend | [#L93](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L93) | [passthrough] Copies `transaction_guid` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | transaction_guid | varchar(36) | Transaction id | — | Backend | [#L138](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L138) | [passthrough] Copies `transaction_guid` from `public.fact_transaction`. |

</details>

## 002. `is_successful`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionCommitted`"]
  n1["`raw_import_cache.transactionRolledBack`"]
  n2["`warehouse_loader.fact_transaction_base`"]
  n3["`public.fact_transaction`"]
  n4["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
  n3 --> n4
```

**Notes:** The commit input is limited to `Create_dm` in [begin−10 minutes, end+30 days]; rollback input is limited to [begin−10 minutes, end+1 day].

<details>
<summary>Lineage table for is_successful</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionCommitted` | 1 row / transaction_guid | transaction_guid | char(37) | Transaction id | — | Backend | [#L2](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L2); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L19-L21) | [passthrough] From MSSQL `tblTransactionCommitted`; the base load only tests whether a commit row joins. |
| `raw_import_cache.transactionRolledBack` | 1 row / transaction_guid | transaction_guid | char(37) | Transaction id | — | Backend | [#L2](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionRolledBack.sql#L2); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionRolledBack.sql#L18-L20) | [passthrough] From MSSQL `tblTransactionRolledBack`; the base load only tests whether a rollback row joins. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | is_successful | boolean | Successful transaction flag | true | Derived | [#L195-L198](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L195-L198) | [conditional] `CASE WHEN tc.Transaction_GUID IS NOT NULL AND tr.Transaction_GUID IS NULL THEN TRUE ELSE FALSE END`: true only when a commit joins in its window and no rollback joins in its window; a late commit can remain false. |
| `public.fact_transaction` | 1 row / transaction_guid | is_successful | boolean | Whether the transaction completed successfully | true | Derived | [#L107](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L107) | [passthrough] Copies `is_successful` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | is_successful | boolean | Success flag | true | Derived | [#L139](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L139) | [passthrough] Copies `is_successful` from `public.fact_transaction`. |

</details>

## 003. `transaction_start_datetime_utc`

```mermaid
flowchart TB
  n0["`raw_import_cache.transaction`"]
  n1["`warehouse_loader.fact_transaction_base`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

<details>
<summary>Lineage table for transaction_start_datetime_utc</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transaction` | 1 row / transaction_guid | create_dm | timestamp | Transaction start time | 2026-10-01 16:10:00 | Backend | [#L15](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L15); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] Reads `create_dm` from `raw_import_cache.transaction`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_start_datetime | timestamp | Transaction start time (UTC) | 2026-10-01 16:10:00 | Backend | [#L212](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L212) | [rename/cast] Casts `raw_import_cache.transaction.create_dm` to timestamp. |
| `public.fact_transaction` | 1 row / transaction_guid | transaction_start_datetime | timestamp | Transaction start time in UTC | 2026-10-01 16:10:00 | Backend | [#L114](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L114) | [passthrough] Copies `transaction_start_datetime` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | transaction_start_datetime_utc | timestamp | Start UTC | 2026-10-01 16:10:00 | Backend | [#L140](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L140) | [rename/cast] Renames `public.fact_transaction.transaction_start_datetime` to `transaction_start_datetime_utc`. |

</details>

## 004. `transaction_start_datetime_los_angeles`

```mermaid
flowchart TB
  n0["`raw_import_cache.transaction`"]
  n1["`warehouse_loader.fact_transaction_base`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

<details>
<summary>Lineage table for transaction_start_datetime_los_angeles</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transaction` | 1 row / transaction_guid | create_dm | timestamp | Transaction start time | 2026-10-01 16:10:00 | Backend | [#L15](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L15); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] Reads `create_dm` from `raw_import_cache.transaction`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_start_datetime | timestamp | Transaction start time (UTC) | 2026-10-01 16:10:00 | Backend | [#L212](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L212) | [rename/cast] Casts `raw_import_cache.transaction.create_dm` to timestamp. |
| `public.fact_transaction` | 1 row / transaction_guid | transaction_start_datetime | timestamp | Transaction start time in UTC | 2026-10-01 16:10:00 | Backend | [#L114](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L114) | [passthrough] Copies `transaction_start_datetime` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | transaction_start_datetime_los_angeles | timestamp | Pacific start datetime | 2026-10-01 09:10:00 | Derived | [#L141](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L141) | [derived] Converts `transaction_start_datetime` from `public.fact_transaction` to US/Pacific time. |

</details>

## 005. `transaction_commit_datetime_utc`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionCommitted`"]
  n1["`warehouse_loader.fact_transaction_base`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

**Notes:** The commit timestamp is included only when `Create_dm` falls in the commit join window.

<details>
<summary>Lineage table for transaction_commit_datetime_utc</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionCommitted` | 1 row / transaction_guid | create_dm | timestamp | Commit time | 2026-10-01 16:11:05 | Backend | [#L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L6); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L19-L21) | [passthrough] Reads `create_dm` from `raw_import_cache.transactionCommitted`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_commit_datetime | timestamp | Transaction commit time (UTC) | 2026-10-01 16:11:05 | Backend | [#L223](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L223) | [passthrough] Reads commit `create_dm`; the commit join window is [begin−10m, end+30d]. |
| `public.fact_transaction` | 1 row / transaction_guid | transaction_commit_datetime | timestamp | Transaction commit time in UTC | 2026-10-01 16:11:05 | Backend | [#L118](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L118) | [passthrough] Copies `transaction_commit_datetime` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | transaction_commit_datetime_utc | timestamp | Commit UTC | 2026-10-01 16:11:05 | Backend | [#L142](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L142) | [passthrough] Copies `transaction_commit_datetime` from `public.fact_transaction`. |

</details>

## 006. `transaction_commit_datetime_los_angeles`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionCommitted`"]
  n1["`warehouse_loader.fact_transaction_base`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

<details>
<summary>Lineage table for transaction_commit_datetime_los_angeles</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionCommitted` | 1 row / transaction_guid | create_dm | timestamp | Commit time | 2026-10-01 16:11:05 | Backend | [#L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L6); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L19-L21) | [passthrough] Reads `create_dm` from `raw_import_cache.transactionCommitted`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_commit_datetime | timestamp | Transaction commit time (UTC) | 2026-10-01 16:11:05 | Backend | [#L223](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L223) | [passthrough] Copies `create_dm` from `raw_import_cache.transactionCommitted`. |
| `public.fact_transaction` | 1 row / transaction_guid | transaction_commit_datetime | timestamp | Transaction commit time in UTC | 2026-10-01 16:11:05 | Backend | [#L118](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L118) | [passthrough] Copies `transaction_commit_datetime` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | transaction_commit_datetime_los_angeles | timestamp | Pacific commit datetime | 2026-10-01 09:11:05 | Derived | [#L143](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L143) | [derived] Converts `transaction_commit_datetime` from `public.fact_transaction` to US/Pacific time. |

</details>

## 007. `transaction_rollback_datetime_utc`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionRolledBack`"]
  n1["`warehouse_loader.fact_transaction_base`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

**Notes:** The rollback timestamp is included only when `Create_dm` falls in the rollback join window.

<details>
<summary>Lineage table for transaction_rollback_datetime_utc</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionRolledBack` | 1 row / transaction_guid | create_dm | timestamp | Rollback time | NULL | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionRolledBack.sql#L3); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionRolledBack.sql#L18-L20) | [passthrough] Reads `create_dm` from `raw_import_cache.transactionRolledBack`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_rollback_datetime | timestamp | Transaction rollback time (UTC) | NULL | Backend | [#L224](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L224) | [passthrough] Copies `create_dm` from `raw_import_cache.transactionRolledBack`. |
| `public.fact_transaction` | 1 row / transaction_guid | transaction_rollback_datetime | timestamp | Transaction rollback time in UTC | NULL | Backend | [#L119](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L119) | [passthrough] Copies `transaction_rollback_datetime` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | transaction_rollback_datetime_utc | timestamp | Rollback UTC | NULL | Backend | [#L144](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L144) | [rename/cast] Renames `public.fact_transaction.transaction_rollback_datetime`; rollback join window is [begin−10m, end+1d]. |

</details>

## 008. `transaction_rollback_datetime_los_angeles`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionRolledBack`"]
  n1["`warehouse_loader.fact_transaction_base`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

<details>
<summary>Lineage table for transaction_rollback_datetime_los_angeles</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionRolledBack` | 1 row / transaction_guid | create_dm | timestamp | Rollback time | NULL | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionRolledBack.sql#L3); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionRolledBack.sql#L18-L20) | [passthrough] Reads `create_dm` from `raw_import_cache.transactionRolledBack`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_rollback_datetime | timestamp | Transaction rollback time (UTC) | NULL | Backend | [#L224](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L224) | [passthrough] Copies `create_dm` from `raw_import_cache.transactionRolledBack`. |
| `public.fact_transaction` | 1 row / transaction_guid | transaction_rollback_datetime | timestamp | Transaction rollback time in UTC | NULL | Backend | [#L119](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L119) | [passthrough] Copies `transaction_rollback_datetime` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | transaction_rollback_datetime_los_angeles | timestamp | Pacific rollback datetime | NULL | Derived | [#L145](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L145) | [derived] Converts `transaction_rollback_datetime` from `public.fact_transaction` to US/Pacific time. |

</details>

## 009. `transaction_end_datetime_utc`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionCommitted`"]
  n1["`raw_import_cache.transactionRolledBack`"]
  n2["`raw_import_cache.transaction`"]
  n3["`warehouse_loader.fact_transaction_base`"]
  n4["`public.fact_transaction`"]
  n5["`analytics.transactions_data_source`"]
  n0 --> n3
  n1 --> n3
  n2 --> n3
  n3 --> n4
  n4 --> n5
```

**Notes:** Uses the later commit or rollback time; ties go to commit, and the start time is the fallback. Commit and rollback joins use their extract windows.

<details>
<summary>Lineage table for transaction_end_datetime_utc</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionCommitted` | 1 row / transaction_guid | create_dm | timestamp | Commit time | 2026-10-01 16:11:05 | Backend | [#L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L6); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L19-L21) | [passthrough] Reads `create_dm` from `raw_import_cache.transactionCommitted`. |
| `raw_import_cache.transactionRolledBack` | 1 row / transaction_guid | create_dm | timestamp | Rollback time | NULL | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionRolledBack.sql#L3); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionRolledBack.sql#L18-L20) | [passthrough] Reads `create_dm` from `raw_import_cache.transactionRolledBack`. |
| `raw_import_cache.transaction` | 1 row / transaction_guid | create_dm | timestamp | Transaction start time | 2026-10-01 16:10:00 | Backend | [#L15](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L15); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] Reads `create_dm` from `raw_import_cache.transaction`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_end_datetime | timestamp | Transaction end time (UTC) | 2026-10-01 16:11:05 | Derived | [#L213-L222](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L213-L222) | [conditional] Uses the later commit or rollback time; falls back to `raw_import_cache.transaction.create_dm`. |
| `public.fact_transaction` | 1 row / transaction_guid | transaction_end_datetime | timestamp | Transaction end time in UTC | 2026-10-01 16:11:05 | Derived | [#L115](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L115) | [passthrough] Carries the transaction end timestamp. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | transaction_end_datetime_utc | timestamp | End UTC | 2026-10-01 16:11:05 | Derived | [#L146](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L146) | [passthrough] Copies `transaction_end_datetime` from `public.fact_transaction`. |

</details>

## 010. `transaction_end_datetime_los_angeles`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionCommitted`"]
  n1["`raw_import_cache.transactionRolledBack`"]
  n2["`raw_import_cache.transaction`"]
  n3["`warehouse_loader.fact_transaction_base`"]
  n4["`public.fact_transaction`"]
  n5["`analytics.transactions_data_source`"]
  n0 --> n3
  n1 --> n3
  n2 --> n3
  n3 --> n4
  n4 --> n5
```

**Notes:** Uses the later commit or rollback time; ties go to commit, and the start time is the fallback. Analytics converts the result to US/Pacific time.

<details>
<summary>Lineage table for transaction_end_datetime_los_angeles</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionCommitted` | 1 row / transaction_guid | create_dm | timestamp | Commit time | 2026-10-01 16:11:05 | Backend | [#L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L6); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L19-L21) | [passthrough] Reads `create_dm` from `raw_import_cache.transactionCommitted`. |
| `raw_import_cache.transactionRolledBack` | 1 row / transaction_guid | create_dm | timestamp | Rollback time | NULL | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionRolledBack.sql#L3); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionRolledBack.sql#L18-L20) | [passthrough] Reads `create_dm` from `raw_import_cache.transactionRolledBack`. |
| `raw_import_cache.transaction` | 1 row / transaction_guid | create_dm | timestamp | Transaction start time | 2026-10-01 16:10:00 | Backend | [#L15](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L15); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] Reads `create_dm` from `raw_import_cache.transaction`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_end_datetime | timestamp | Transaction end time (UTC) | 2026-10-01 16:11:05 | Derived | [#L213-L222](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L213-L222) | [conditional] Uses the later commit or rollback time; falls back to `raw_import_cache.transaction.create_dm`. |
| `public.fact_transaction` | 1 row / transaction_guid | transaction_end_datetime | timestamp | Transaction end time in UTC | 2026-10-01 16:11:05 | Derived | [#L115](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L115) | [passthrough] Carries the transaction end timestamp. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | transaction_end_datetime_los_angeles | timestamp | Pacific end datetime | 2026-10-01 09:11:05 | Derived | [#L147](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L147) | [derived] Converts `transaction_end_datetime` from `public.fact_transaction` to US/Pacific time. |

</details>

## 011. `transaction_end_datetime_local`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionCommitted`"]
  n1["`raw_import_cache.transactionRolledBack`"]
  n2["`raw_import_cache.transaction`"]
  n3["`raw_import_cache.postalCodeTimeZone`"]
  n4["`warehouse_loader.fact_transaction_base`"]
  n5["`public.fact_transaction`"]
  n6["`analytics.transactions_data_source`"]
  n0 --> n4
  n1 --> n4
  n2 --> n4
  n3 --> n4
  n4 --> n5
  n5 --> n6
```

**Notes:** The end time is the later commit or rollback time, falling back to `raw_import_cache.transaction.create_dm`. The local time is calculated in `public.fact_transaction` using `public.dim_theater.theater_time_zone_name`, which `factTransaction.sql` joins to the `warehouse_loader.fact_transaction_base` row; the value is sourced from `raw_import_cache.postalCodeTimeZone.time_zone_name` via the theater dimension. It is NULL whenever the theater has no time zone (`public.dim_theater.theater_time_zone_name` is NULL), which includes the Unknown theater and real theaters whose ZIP has no `raw_import_cache.postalCodeTimeZone` match. `theater_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Theater_pkey = dim_theater.theater_id` and `transaction.Create_dm` is in [`effective_datetime`, `expiration_datetime`); unmatched rows use the Unknown theater row (`theater_id` NULL). Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for transaction_end_datetime_local</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionCommitted` | 1 row / transaction_guid | create_dm | timestamp | Commit time (UTC) | 2026-10-01 16:11:05 | Backend | [#L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L6); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L19-L21) | [passthrough] Extracted from MSSQL `tblTransactionCommitted.Create_dm`. |
| `raw_import_cache.transactionRolledBack` | 1 row / transaction_guid | create_dm | timestamp | Rollback time (UTC) | NULL | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionRolledBack.sql#L3); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionRolledBack.sql#L18-L20) | [passthrough] Extracted from MSSQL `tblTransactionRolledBack.Create_dm`. |
| `raw_import_cache.transaction` | 1 row / transaction_guid | create_dm | timestamp | Transaction start (UTC) | 2026-10-01 16:10:00 | Backend | [#L15](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L15); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] Extracted from MSSQL `tblTransaction.Create_dm`. |
| `raw_import_cache.postalCodeTimeZone` | 1 row / postal_code | time_zone_name | varchar(50) | Theater time zone source for the dimension lookup | America/Los_Angeles | Third-party |  | [passthrough] No extract or copy SQL in the repo; `public.dim_theater` resolves the theater ZIP to this time zone. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_end_datetime | timestamp | Transaction end (UTC) | 2026-10-01 16:11:05 | Derived | [#L213-L222](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L213-L222) | [conditional] Later of commit or rollback (a tie goes to commit), else `transaction.Create_dm`. Commit joined if in [begin-10m, end+30d], rollback if in [begin-10m, end+1d]. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | theater_time_zone_name | varchar(50) | Theater time zone used for the local end time | America/Los_Angeles | Third-party | [#L162-L163](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L162-L163) | [lookup] `public.dim_theater.theater_time_zone_name` joined on the base row's `theater_key` in `factTransaction.sql`; NULL whenever the theater has no time zone, including the Unknown theater. `theater_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Theater_pkey = dim_theater.theater_id` and `transaction.Create_dm` is in [`effective_datetime`, `expiration_datetime`); unmatched rows use the Unknown theater row (`theater_id` NULL). |
| `public.fact_transaction` | 1 row / transaction_guid | transaction_end_datetime_local | timestamp | End time in theater time zone | 2026-10-01 09:11:05 | Derived | [#L116-L117](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L116-L117) | [derived] `CONVERT_TIMEZONE(theater_time_zone_name, transaction_end_datetime)`, using the time zone from the base row's `dim_theater` join. NULL whenever `theater_time_zone_name` is NULL, not only for the Unknown theater. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | transaction_end_datetime_local | timestamp | End local | 2026-10-01 09:11:05 | Derived | [#L148](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L148) | [passthrough] Copies `public.fact_transaction.transaction_end_datetime_local`. |

</details>

## 012. `deltareleasetopurchasedate`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionCommitted`"]
  n1["`raw_import_cache.transactionRolledBack`"]
  n2["`raw_import_cache.transaction`"]
  n3["`raw_import_cache.movieDetail`"]
  n4["`raw_import_cache.movieDetailDeleted`"]
  n5["`warehouse_loader.fact_transaction_base`"]
  n6["`public.fact_transaction`"]
  n7["`analytics.transactions_data_source`"]
  n0 --> n5
  n1 --> n5
  n2 --> n5
  n3 --> n6
  n4 --> n6
  n5 --> n6
  n6 --> n7
```

**Notes:** `public.dim_movie` joins to `public.fact_transaction`. The movie release date comes from `raw_import_cache.movieDetail.date_released`, with `raw_import_cache.movieDetailDeleted.date_released` as fallback. The transaction end time flows through `warehouse_loader.fact_transaction_base` and `public.fact_transaction`. Analytics compares the release date with the end time converted to US/Pacific and truncated to a day. Value column: `public.dim_movie.movie_release_date`. `movie_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Movie_detail_id = dim_movie.movie_id`; unmatched rows use the Unknown row (`movie_id` NULL).

<details>
<summary>Lineage table for deltareleasetopurchasedate</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.movieDetail` | 1 row / movie_detail_id | date_released | timestamp | Release date (active movies) | 2026-09-14 00:00:00 | Backend | [#L17](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_movieDetail.sql#L17); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_movieDetail.sql#L4-L6) | [passthrough] Full daily snapshot of MSSQL `movie_detail`. |
| `raw_import_cache.movieDetailDeleted` | 1 row / movie_detail_id | date_released | timestamp | Release date (deleted movies) | 2026-09-14 00:00:00 | Backend | [#L17](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_movieDetailDeleted.sql#L17); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_movieDetailDeleted.sql#L4-L6) | [passthrough] Full daily snapshot of MSSQL `Movie_Detail_Deleted`. |
| `raw_import_cache.transactionCommitted` | 1 row / transaction_guid | create_dm | timestamp | Commit time | 2026-10-01 16:11:05 | Backend | [#L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L6); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L19-L21) | [passthrough] Reads `create_dm` from `raw_import_cache.transactionCommitted`. |
| `raw_import_cache.transactionRolledBack` | 1 row / transaction_guid | create_dm | timestamp | Rollback time | NULL | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionRolledBack.sql#L3); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionRolledBack.sql#L18-L20) | [passthrough] Reads `create_dm` from `raw_import_cache.transactionRolledBack`. |
| `raw_import_cache.transaction` | 1 row / transaction_guid | create_dm | timestamp | Transaction start time | 2026-10-01 16:10:00 | Backend | [#L15](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L15); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] Reads `create_dm` from `raw_import_cache.transaction`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_end_datetime | timestamp | Transaction end time UTC | 2026-10-01 16:11:05 | Derived | [#L213-L222](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L213-L222) | [conditional] Later of commit or rollback time (a tie goes to commit), else `raw_import_cache.transaction.create_dm`, as in 009. |
| `public.fact_transaction` | 1 row / transaction_guid | transaction_end_datetime | timestamp | Transaction end time UTC | 2026-10-01 16:11:05 | Derived | [#L115](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L115) | [passthrough] Copies `transaction_end_datetime` from `warehouse_loader.fact_transaction_base`. |
| `public.fact_transaction` | 1 row / transaction_guid | movie_release_date | date | Movie release date | 2026-09-14 | Backend | [#L346-L347](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L346-L347) | [lookup] `public.dim_movie.movie_release_date` joined on `movie_key`; `movieDetail.date_released` overrides `movieDetailDeleted.date_released`. `movie_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Movie_detail_id = dim_movie.movie_id`; unmatched rows use the Unknown row (`movie_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | deltareleasetopurchasedate | int | Days from release to purchase day (Pacific) | 17 | Derived | [#L149](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L149) | [derived] `DATEDIFF(day, dim_movie.movie_release_date, DATE_TRUNC('day', CONVERT_TIMEZONE('US/Pacific', ft.transaction_end_datetime)))`. NULL if the movie is unknown or has no release date. |

</details>

## 013. `deltareleasetoshowtimedate`

```mermaid
flowchart TB
  n0["`raw_import_cache.movieDetail`"]
  n1["`raw_import_cache.movieDetailDeleted`"]
  n2["`raw_import_cache.transactionPerformanceAttribute`"]
  n3["`warehouse_loader.fact_transaction_base`"]
  n4["`public.fact_transaction`"]
  n5["`analytics.transactions_data_source`"]
  n0 --> n4
  n1 --> n4
  n2 --> n3
  n3 --> n4
  n4 --> n5
```

**Notes:** `public.dim_movie` joins to `public.fact_transaction`. The movie release date comes from `raw_import_cache.movieDetail.date_released`, with `raw_import_cache.movieDetailDeleted.date_released` as fallback. The showtime timestamp comes from `raw_import_cache.transactionPerformanceAttribute.Performance_dm` and flows through the base and public fact. Analytics compares the release date with `public.fact_transaction.performance_datetime_local`, truncated to a day. Value column: `public.dim_movie.movie_release_date`. `movie_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Movie_detail_id = dim_movie.movie_id`; unmatched rows use the Unknown row (`movie_id` NULL).

<details>
<summary>Lineage table for deltareleasetoshowtimedate</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.movieDetail` | 1 row / movie_detail_id | date_released | timestamp | Release date (active movies) | 2026-09-14 00:00:00 | Backend | [#L17](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_movieDetail.sql#L17); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_movieDetail.sql#L4-L6) | [passthrough] Full daily snapshot of MSSQL `movie_detail`. |
| `raw_import_cache.movieDetailDeleted` | 1 row / movie_detail_id | date_released | timestamp | Release date (deleted movies) | 2026-09-14 00:00:00 | Backend | [#L17](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_movieDetailDeleted.sql#L17); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_movieDetailDeleted.sql#L4-L6) | [passthrough] Full daily snapshot of MSSQL `Movie_Detail_Deleted`. |
| `raw_import_cache.transactionPerformanceAttribute` | 1 row / transaction_guid + Perf_id | Performance_dm | timestamp | Performance datetime (theater local) | 2026-10-05 19:30:00 | Backend | [#L8](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionPerformanceAttribute.sql#L8); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionPerformanceAttribute.sql#L19-L21) | [passthrough] Source of `performance_datetime_local`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | performance_datetime_local | timestamp | Performance datetime (theater local) | 2026-10-05 19:30:00 | Backend | [#L225](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L225) | [passthrough] Copies `tpa.Performance_dm`; TPA is joined when its `Create_dm` is in [begin−10m, end+1d]. |
| `public.fact_transaction` | 1 row / transaction_guid | performance_datetime_local | timestamp | Performance datetime (theater local) | 2026-10-05 19:30:00 | Backend | [#L120](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L120) | [passthrough] Copies `performance_datetime_local` from `warehouse_loader.fact_transaction_base`. |
| `public.fact_transaction` | 1 row / transaction_guid | movie_release_date | date | Movie release date | 2026-09-14 | Backend | [#L346-L347](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L346-L347) | [lookup] `public.dim_movie.movie_release_date` joined on `movie_key`; `movieDetail.date_released` overrides `movieDetailDeleted.date_released`. `movie_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Movie_detail_id = dim_movie.movie_id`; unmatched rows use the Unknown row (`movie_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | deltareleasetoshowtimedate | int | Days from release to show day | 21 | Derived | [#L150](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L150) | [derived] `DATEDIFF(day, movie_release_date, DATE_TRUNC('day', performance_datetime_local))`. The show date is theater-local and not converted. |

</details>

## 014. `deltapurchasetoshowtimedate`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionCommitted`"]
  n1["`raw_import_cache.transactionRolledBack`"]
  n2["`raw_import_cache.transaction`"]
  n3["`raw_import_cache.transactionPerformanceAttribute`"]
  n4["`warehouse_loader.fact_transaction_base`"]
  n5["`public.fact_transaction`"]
  n6["`analytics.transactions_data_source`"]
  n0 --> n4
  n1 --> n4
  n2 --> n4
  n3 --> n4
  n4 --> n5
  n5 --> n6
```

**Notes:** Analytics calculates the day difference from `public.fact_transaction.transaction_end_datetime` (US/Pacific day) to `performance_datetime_local` (theater-local day). The end time uses commit/rollback event times, falling back to `raw_import_cache.transaction.create_dm`; performance time comes from `raw_import_cache.transactionPerformanceAttribute.Performance_dm`.

<details>
<summary>Lineage table for deltapurchasetoshowtimedate</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionCommitted` | 1 row / transaction_guid | create_dm | timestamp | Commit time | 2026-10-01 16:11:05 | Backend | [#L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L6); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L19-L21) | [passthrough] Reads `create_dm` from `raw_import_cache.transactionCommitted`. |
| `raw_import_cache.transactionRolledBack` | 1 row / transaction_guid | create_dm | timestamp | Rollback time | NULL | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionRolledBack.sql#L3); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionRolledBack.sql#L18-L20) | [passthrough] Reads `create_dm` from `raw_import_cache.transactionRolledBack`. |
| `raw_import_cache.transaction` | 1 row / transaction_guid | create_dm | timestamp | Transaction start time | 2026-10-01 16:10:00 | Backend | [#L15](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L15); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] Reads `create_dm` from `raw_import_cache.transaction`. |
| `raw_import_cache.transactionPerformanceAttribute` | 1 row / transaction_guid + Perf_id | Performance_dm | timestamp | Local showtime | 2026-10-05 19:30:00 | Backend | [#L8](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionPerformanceAttribute.sql#L8); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionPerformanceAttribute.sql#L19-L21) | [passthrough] From MSSQL `tblTransaction_PerformanceAttribute`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_end_datetime; performance_datetime_local | timestamp; timestamp | End (UTC); showtime (local) | 2026-10-01 16:11:05; 2026-10-05 19:30:00 | Derived | [factTransactionBase.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql) | [conditional] End time as in 009. [passthrough] `tpa.Performance_dm`. |
| `public.fact_transaction` | 1 row / transaction_guid | transaction_end_datetime; performance_datetime_local | timestamp; timestamp | End (UTC); showtime (local) | 2026-10-01 16:11:05; 2026-10-05 19:30:00 | Derived | [factTransaction.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql) | [passthrough] Copies both columns from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | deltapurchasetoshowtimedate | int | Days from purchase day (Pacific) to show day (local) | 4 | Derived | [#L151](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L151) | [derived] `DATEDIFF(day, DATE_TRUNC('day', CONVERT_TIMEZONE('US/Pacific', transaction_end_datetime)), DATE_TRUNC('day', performance_datetime_local))`. |

</details>

## 015. `point_of_sale_confirmation_code`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionCommitted`"]
  n1["`warehouse_loader.fact_transaction_base`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

**Notes:** The first three characters of the confirmation code also drive `return_type` when they match EXH, REF, or RET.

<details>
<summary>Lineage table for point_of_sale_confirmation_code</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionCommitted` | 1 row / transaction_guid | Confirmation_cd | varchar(40) | POS confirmation code | A0103339362 | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L3); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L19-L21) | [passthrough] Reads `confirmation_cd` from `raw_import_cache.transactionCommitted`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | point_of_sale_confirmation_code | varchar(40) | POS confirmation code | A0103339362 | Backend | [#L199](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L199) | [passthrough] Copies `confirmation_cd` from `raw_import_cache.transactionCommitted`. |
| `public.fact_transaction` | 1 row / transaction_guid | point_of_sale_confirmation_code | varchar(40) | POS confirmation code | A0103339362 | Backend | [#L108](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L108) | [passthrough] Copies `point_of_sale_confirmation_code` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | point_of_sale_confirmation_code | varchar(40) | POS confirmation code | A0103339362 | Backend | [#L152](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L152) | [passthrough] Copies `point_of_sale_confirmation_code` from `public.fact_transaction`. |

</details>

## 016. `is_reserved_seating`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionCommitted`"]
  n1["`warehouse_loader.fact_transaction_base`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

<details>
<summary>Lineage table for is_reserved_seating</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionCommitted` | 1 row / transaction_guid | reservedseats_tx | varchar(512) | Reserved-seat payload | A10,A11 | Backend | [#L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L4); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L19-L21) | [passthrough] Reads `reservedseats_tx` from `raw_import_cache.transactionCommitted`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | is_reserved_seating | boolean | Reserved-seating flag | true | Derived | [#L200-L203](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L200-L203) | [conditional] TRUE when `reservedseats_tx` is nonblank; otherwise FALSE. |
| `public.fact_transaction` | 1 row / transaction_guid | is_reserved_seating | boolean | Whether reserved seating was selected | true | Derived | [#L109](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L109) | [passthrough] Copies `is_reserved_seating` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | is_reserved_seating | boolean | Reserved seating flag | true | Derived | [#L153](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L153) | [passthrough] Copies `is_reserved_seating` from `public.fact_transaction`. |

</details>

## 017. `reserved_seats`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionCommitted`"]
  n1["`warehouse_loader.fact_transaction_base`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

<details>
<summary>Lineage table for reserved_seats</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionCommitted` | 1 row / transaction_guid | reservedseats_tx | varchar(512) | Reserved-seat payload | A10,A11 | Backend | [#L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L4); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L19-L21) | [passthrough] Reads `reservedseats_tx` from `raw_import_cache.transactionCommitted`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | reserved_seats | varchar(100) | Reserved seats | A10,A11 | Backend | [#L204-L207](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L204-L207) | [conditional] Trims `reservedseats_tx` from `raw_import_cache.transactionCommitted`; blank becomes NULL. |
| `public.fact_transaction` | 1 row / transaction_guid | reserved_seats | varchar(100) | Reserved seat identifiers | A10,A11 | Backend | [#L110](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L110) | [passthrough] Copies `reserved_seats` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | reserved_seats | varchar(100) | Reserved seats | A10,A11 | Backend | [#L154](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L154) | [passthrough] Copies `reserved_seats` from `public.fact_transaction`. |

</details>

## 018. `loyalty_code`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionCommitted`"]
  n1["`warehouse_loader.fact_transaction_base`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

<details>
<summary>Lineage table for loyalty_code</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionCommitted` | 1 row / transaction_guid | loyalty_cd | varchar(40) | Loyalty code | 1101000070540337 | Backend | [#L5](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L5); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L19-L21) | [passthrough] Reads `loyalty_cd` from `raw_import_cache.transactionCommitted`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | loyalty_code | varchar(40) | Loyalty code | 1101000070540337 | Backend | [#L208-L211](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L208-L211) | [conditional] Trims `loyalty_cd` from `raw_import_cache.transactionCommitted`; blank becomes NULL. |
| `public.fact_transaction` | 1 row / transaction_guid | loyalty_code | varchar(40) | Loyalty code on the transaction | 1101000070540337 | Backend | [#L111](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L111) | [passthrough] Copies `loyalty_code` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | loyalty_code | varchar(40) | Loyalty code | 1101000070540337 | Backend | [#L155](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L155) | [passthrough] Copies `loyalty_code` from `public.fact_transaction`. |

</details>

## 019. `performance_datetime_local`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionPerformanceAttribute`"]
  n1["`warehouse_loader.fact_transaction_base`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

<details>
<summary>Lineage table for performance_datetime_local</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionPerformanceAttribute` | 1 row / transaction_guid + Perf_id | Performance_dm | timestamp | Local performance time | 2026-10-05 19:30:00 | Backend | [#L8](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionPerformanceAttribute.sql#L8); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionPerformanceAttribute.sql#L19-L21) | [passthrough] Reads `performance_dm` from `raw_import_cache.transactionPerformanceAttribute`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | performance_datetime_local | timestamp | Local performance time | 2026-10-05 19:30:00 | Backend | [#L225](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L225) | [passthrough] Copies `performance_dm` from `raw_import_cache.transactionPerformanceAttribute`; TPA is joined when its `Create_dm` is in [begin−10m, end+1d]. |
| `public.fact_transaction` | 1 row / transaction_guid | performance_datetime_local | timestamp | Performance time associated with the transaction | 2026-10-05 19:30:00 | Backend | [#L120](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L120) | [passthrough] Carries the performance time. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | performance_datetime_local | timestamp | Performance local | 2026-10-05 19:30:00 | Backend | [#L156](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L156) | [passthrough] Copies `performance_datetime_local` from `public.fact_transaction`. |

</details>

## 020. `payment_types`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionPayment`"]
  n1["`public.fact_payment`"]
  n2["`warehouse_loader.fact_payment_aggregate`"]
  n3["`public.fact_transaction`"]
  n4["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
```

**Notes:** `public.dim_payment_instrument` and `public.dim_payment_type` contribute payment-type values in the payment aggregate. The field aggregates `public.dim_payment_type.payment_type_id` for each transaction. Temporary ETL tables excluded from the flow: `#payment_instrument_lookup` and `#dim_payment_type_temp` (instrument resolution in `public.fact_payment`) and `#fact_payment_aggregate` (built before the upsert into `warehouse_loader.fact_payment_aggregate`). `public.fact_payment` loads only payments whose transaction is in `warehouse_loader.fact_transaction_base` (so Subscription Purchase rows are excluded); the base table filters rows and is not shown in the flow.

<details>
<summary>Lineage table for payment_types</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionPayment` | 1 row / transaction_guid + payment_guid | Payment_tp | varchar(40) | Payment type at payment time | Apple Pay | Backend | [#L5](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionPayment.sql#L5); [#L33-L51](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionPayment.sql#L33-L51) | [passthrough] Hourly extract of MSSQL `tblTransaction_Payment.Payment_tp`. |
| `raw_import_cache.transactionPayment` | 1 row / transaction_guid + payment_guid | Account_cd | varchar(600) | Instrument code. NULLed in the extract for card and wallet types | (blank) | Backend | [#L6-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionPayment.sql#L6-L22); [#L33-L51](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionPayment.sql#L33-L51) | [conditional] Extract returns NULL for Credit Card, Masterpass, PayPal(OneTouch), Braintree Nonce/Token, Visa Checkout, Venmo, Android Pay, Apple Pay, V.me, Generic_Refund. Otherwise Account_cd. |
| `public.fact_payment` | 1 row / transaction_guid + payment_guid | payment_type_id | varchar(40) | Payment type of the payment's instrument | Apple Pay | ETL | [#L19-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/factPaymentAggregate.sql#L19-L22) | [lookup] `public.dim_payment_type.payment_type_id` reached through `payment_instrument_key` → `dim_payment_instrument.original_payment_type_key` (not `final_payment_type_key`). The instrument key is resolved in `factPayment.sql`: blank or NULL `Account_cd` → the placeholder instrument with `lookup_value = ''` and the raw `Payment_tp` type key; otherwise `Account_cd` matched on primary_card_number, secondary_card_number or payment_instrument_id (type re-checked for Exhibitor Discount/Reward/Subscription and Loyalty Card). |
| `warehouse_loader.fact_payment_aggregate` | 1 row / transaction_guid | payment_types | varchar(200) | Distinct payment types, A-Z | Credit Card,Promotion Codes | Derived | [#L11-L12](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/factPaymentAggregate.sql#L11-L12) | [lookup/aggregate] Join fact_payment to dim_payment_instrument (payment_instrument_key) to dim_payment_type on **original_payment_type_key**. GROUP BY txn and payment_type_id (distinct). `LEFT(LISTAGG(payment_type_id, ',') WITHIN GROUP (ORDER BY payment_type_id), 200)`. Upserted for txns with start in window. Gift cards resolved to SVS rows carry '' and contribute nothing; gift-card-only txns get ''. |
| `public.fact_transaction` | 1 row / transaction_guid | payment_types | varchar(200) | Payment-type labels | Credit Card,Promotion Codes | Derived | [#L112](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L112) | [passthrough] LEFT JOIN fact_payment_aggregate on transaction_guid. NULL if there are no payments. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | payment_types | varchar(200) | Payment types | Credit Card,Promotion Codes | Derived | [#L157](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L157) | [passthrough] Copies `payment_types` from `public.fact_transaction`. |

</details>

## 021. `processor_order_ids`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionPayment`"]
  n1["`raw_import_cache.processorBraintreeAuthorizationResponse`"]
  n2["`raw_import_cache.processorBraintreeRefundResponse`"]
  n3["`raw_import_cache.paypalTRRDetail`"]
  n4["`raw_import_cache.paypalSTLDetail`"]
  n5["`public.fact_payment`"]
  n6["`warehouse_loader.fact_payment_aggregate`"]
  n7["`public.fact_transaction`"]
  n8["`analytics.transactions_data_source`"]
  n0 --> n5
  n1 --> n5
  n2 --> n5
  n3 --> n5
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n7 --> n8
```

**Notes:** `public.fact_payment` derives processor_order_id with COALESCE in this order. Each join is processor/refund specific, so later candidates act as fallbacks only where that join applies; this is not one universal primary source. Temporary ETL tables excluded from the flow: `#fact_payment_processor_order_id_aggregate` and `#fact_payment_aggregate`, which are merged before the upsert into `warehouse_loader.fact_payment_aggregate`. `public.fact_payment` loads only payments whose transaction is in `warehouse_loader.fact_transaction_base` (so Subscription Purchase rows are excluded); the base table filters rows and is not shown in the flow.

<details>
<summary>Lineage table for processor_order_ids</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionPayment` | 1 row / transaction_guid + payment_guid | Payment_tp; transaction_tp | varchar(40); varchar(40) | Drives payment rows and gates processor joins | PayPalOneTouch; (purchase) | Backend | [transactionPayment.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionPayment.sql); [#L33-L51](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionPayment.sql#L33-L51) | [passthrough] Joined to fact_transaction_base on Transaction_GUID. Create_dm in [begin-10m, end+1d]. |
| `raw_import_cache.processorBraintreeAuthorizationResponse` | 1 row / transaction_guid + payment_guid | BraintreeTransaction_cd | varchar(10) | Braintree auth id | gkwdck4m | Third-party | [#L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/processorBraintreeAuthorizationResponse.sql#L4); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/processorBraintreeAuthorizationResponse.sql#L18-L20) | [passthrough] Join on transaction_guid AND payment_guid, non-refund txn_tp, Create_dm window. |
| `raw_import_cache.processorBraintreeRefundResponse` | 1 row / transaction_guid | BraintreeTransaction_cd | varchar(10) | Braintree refund id | 6jbfwgpf | Third-party | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/processorBraintreeRefundResponse.sql#L3); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/processorBraintreeRefundResponse.sql#L18-L20) | [passthrough] Join on transaction_guid. Payment_tp in (Android Pay, Braintree Nonce, Apple Pay, PayPalOneTouch, Braintree Token). txn_tp = REFUND. |
| `raw_import_cache.paypalTRRDetail` | 1 row / transaction_id | transaction_id | varchar(24) | PayPal TRR id | 5XK12345AB678901C | Third-party | [#L3-L10](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/paypal/sql/warehouse_raw_import_cache_payPalTRR.sql#L3-L10) | [passthrough] Loaded by the `paypal` DAG. Join `UPPER(invoice_id)=transaction_guid`, Payment_tp='PayPalOneTouch', transactional_status='S', initiation date in [begin, end+60d]. |
| `raw_import_cache.paypalSTLDetail` | 1 row / transaction_id | transaction_id | varchar(24) | PayPal STL id | 5XK12345AB678901C | Third-party | [#L2-L9](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/paypal/sql/warehouse_raw_import_cache_payPalSTL.sql#L2-L9) | [passthrough] Loaded by the `paypal` DAG. Same join as TRR, without the status filter. |
| `public.fact_payment` | 1 row / transaction_guid + payment_guid | processor_order_id | varchar(24) | Processor order id | GKWDCK4M | Third-party | [#L238-L243](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factPayment.sql#L238-L243) | [conditional] `COALESCE(UPPER(auth_resp.BraintreeTransaction_cd), UPPER(refund_resp.BraintreeTransaction_cd), trr.transaction_id, stl.transaction_id)`. |
| `warehouse_loader.fact_payment_aggregate` | 1 row / transaction_guid | processor_order_ids | varchar(124) | Distinct processor ids, sorted | GKWDCK4M | Derived | [#L42-L43](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/factPaymentAggregate.sql#L42-L43) | [aggregate] DISTINCT (txn, processor_order_id). `LEFT(LISTAGG(processor_order_id, ',') WITHIN GROUP (ORDER BY processor_order_id), 124)`. NULLs ignored. Merged into the payment aggregate. |
| `public.fact_transaction` | 1 row / transaction_guid | processor_order_ids | varchar(124) | Processor order ids | GKWDCK4M | Derived | [#L113](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L113) | [passthrough] Copies `processor_order_ids` from `warehouse_loader.fact_payment_aggregate` (LEFT JOIN on transaction_guid). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | processor_order_ids | varchar(124) | Processor order ids | GKWDCK4M | Derived | [#L158](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L158) | [passthrough] Copies `processor_order_ids` from `public.fact_transaction`. |

</details>

## 022. `affiliate_name`

```mermaid
flowchart TB
  n0["`raw_import_cache.affiliate`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_affiliate` joined to `public.fact_transaction`. Value column: `public.dim_affiliate.affiliate_name`.

<details>
<summary>Lineage table for affiliate_name</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.affiliate` | 1 row / affiliate_id | Affiliate_nm | varchar(400) | Affiliate name | iPhone App | Backend | [#L2](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_affiliate.sql#L2); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_affiliate.sql#L4-L6) | [passthrough] Full daily snapshot of `tblAffiliate`. |
| `public.fact_transaction` | 1 row / transaction_guid | affiliate_name | varchar(400) | Affiliate name | iPhone App | Backend | [#L344-L345](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L344-L345) | [lookup] `public.dim_affiliate.affiliate_name` joined on `affiliate_key`. Set by UPDATE from `raw_import_cache.affiliate.Affiliate_nm`; NULL for IDs seeded only from `raw_import_cache.transaction`. `affiliate_key` is set in `warehouse_loader.fact_transaction_base` where `dim_affiliate.affiliate_id = raw_import_cache.transaction.Affiliate_id`; NULL or unmatched IDs use the `affiliate_id = 0` (Unknown) row. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | affiliate_name | varchar(400) | Affiliate name | iPhone App | Backend | [#L159](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L159) | [lookup] `dim_affiliate.affiliate_name` on affiliate_key. |

</details>

## 023. `affiliate_group_name`

```mermaid
flowchart TB
  n0["`raw_import_cache.affiliate`"]
  n1["`raw_import_cache.affiliateGroupMapping`"]
  n2["`raw_import_cache.affiliateGroup`"]
  n3["`public.fact_transaction`"]
  n4["`analytics.transactions_data_source`"]
  n0 --> n3
  n1 --> n3
  n2 --> n3
  n3 --> n4
```

**Notes:** `public.dim_affiliate` is joined to `public.fact_transaction`. The value is `public.dim_affiliate.affiliate_group_name`, built from `raw_import_cache.affiliateGroup.name` via `raw_import_cache.affiliateGroupMapping`. The repo contains the dimension SQL but not extract/load jobs for these mapping tables.

<details>
<summary>Lineage table for affiliate_group_name</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.affiliate` | 1 row / affiliate_id | Affiliate_id | integer | Affiliate key used to join affiliate group mapping | 11879 | Backend | [#L1](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_affiliate.sql#L1); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_affiliate.sql#L4-L6) | [passthrough] Full daily snapshot of `tblAffiliate`. |
| `raw_import_cache.affiliateGroupMapping` | 1 row / affiliate_id + affiliate_group_id | affiliate_id; affiliate_group_id | int; int | Affiliate-to-group mapping | 11879; — | Backend |  | [passthrough] Loader not present in this repo (no extract/copy SQL). Table exists in prd. |
| `raw_import_cache.affiliateGroup` | 1 row / id | id; name | int; varchar(100) | Affiliate group | —; iPhone App | Backend |  | [passthrough] Loader not present in this repo (no extract/copy SQL). Table exists in prd. |
| `public.fact_transaction` | 1 row / transaction_guid | affiliate_group_name | varchar(100) | Affiliate group | iPhone App | Backend | [#L344-L345](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L344-L345) | [lookup] `public.dim_affiliate.affiliate_group_name` joined on `affiliate_key`. Set by UPDATE from `affiliateGroup.name` through `affiliateGroupMapping` (many-to-many, so the chosen group is not deterministic when an affiliate has several). `affiliate_key` is set in `warehouse_loader.fact_transaction_base` where `dim_affiliate.affiliate_id = raw_import_cache.transaction.Affiliate_id`; NULL or unmatched IDs use the `affiliate_id = 0` (Unknown) row. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | affiliate_group_name | varchar(100) | Affiliate group | iPhone App | Backend | [#L160](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L160) | [lookup] `dim_affiliate.affiliate_group_name`. |

</details>

## 024. `affiliate_category_name`

```mermaid
flowchart TB
  n0["`raw_import_cache.affiliate`"]
  n1["`raw_import_cache.affiliateCategory`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
```

**Notes:** `public.dim_affiliate` joined to `public.fact_transaction`. Value column: `public.dim_affiliate.affiliate_category_name`. Value source: `raw_import_cache.affiliateCategory.category_nm`.

<details>
<summary>Lineage table for affiliate_category_name</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.affiliate` | 1 row / affiliate_id | category_id | int | Category key used to look up affiliate category | 7 | Backend | [#L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_affiliate.sql#L6); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_affiliate.sql#L4-L6) | [passthrough] Full daily snapshot of `tblAffiliate`. |
| `raw_import_cache.affiliateCategory` | 1 row / category_id | Category_id; Category_nm | int; varchar(480) | Category | 7; Fandango Mobile Devices | Backend | [#L1-L2](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_affiliateCategory.sql#L1-L2); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_affiliateCategory.sql#L4-L6) | [passthrough] Full snapshot of `tblAffiliateCategory`. |
| `public.fact_transaction` | 1 row / transaction_guid | affiliate_category_name | varchar(480) | Affiliate category | Fandango Mobile Devices | Backend | [#L344-L345](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L344-L345) | [lookup] `public.dim_affiliate.affiliate_category_name` joined on `affiliate_key`. Set by UPDATE from `affiliateCategory.Category_nm` on `category_id`. `affiliate_key` is set in `warehouse_loader.fact_transaction_base` where `dim_affiliate.affiliate_id = raw_import_cache.transaction.Affiliate_id`; NULL or unmatched IDs use the `affiliate_id = 0` (Unknown) row. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | affiliate_category_name | varchar(480) | Affiliate category | Fandango Mobile Devices | Backend | [#L161](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L161) | [lookup] `dim_affiliate.affiliate_category_name`. |

</details>

## 025. `affiliate_id`

```mermaid
flowchart TB
  n0["`raw_import_cache.transaction`"]
  n1["`raw_import_cache.affiliate`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
```

**Notes:** `public.dim_affiliate` joins `public.fact_transaction`. Primary: `raw_import_cache.affiliate`; `raw_import_cache.transaction` seeds IDs missing from affiliate. Value column: `public.dim_affiliate.affiliate_id`.

<details>
<summary>Lineage table for affiliate_id</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transaction` | 1 row / transaction_guid | Affiliate_id | integer | Affiliate on the transaction | 11879 | Backend | [#L9](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L9); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] From `tblTransaction`. Also seeds dim_affiliate ids missing from `affiliate`. |
| `raw_import_cache.affiliate` | 1 row / affiliate_id | Affiliate_id | integer | Affiliate id | 11879 | Backend | [#L1](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_affiliate.sql#L1); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_affiliate.sql#L4-L6) | [passthrough] Full daily snapshot of `tblAffiliate`. |
| `public.fact_transaction` | 1 row / transaction_guid | affiliate_id | int | Affiliate id | 11879 | Backend | [#L344-L345](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L344-L345) | [lookup] `public.dim_affiliate.affiliate_id` joined on `affiliate_key`. IDs are inserted from `raw_import_cache.affiliate`, plus `raw_import_cache.transaction` IDs not yet in the dimension. `affiliate_key` is set in `warehouse_loader.fact_transaction_base` where `dim_affiliate.affiliate_id = raw_import_cache.transaction.Affiliate_id`; NULL or unmatched IDs use the `affiliate_id = 0` (Unknown) row. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | affiliate_id | int | Affiliate id | 11879 | Backend | [#L162](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L162) | [lookup] `dim_affiliate.affiliate_id`. 0 when the transaction affiliate is NULL or unmatched. |

</details>

## 026. `channel`

```mermaid
flowchart TB
  n0["`raw_import_cache.transaction`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_channel` joined to `public.fact_transaction`. Value column: `public.dim_channel.channel_group`.

<details>
<summary>Lineage table for channel</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transaction` | 1 row / transaction_guid | Channel_cd | varchar(40) | Purchase channel code | WAP | Backend | [#L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L4); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] From `tblTransaction.Channel_cd`. |
| `public.fact_transaction` | 1 row / transaction_guid | channel_group | varchar(10) | Channel group | Mobile | Derived | [#L348-L349](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L348-L349) | [lookup/conditional] `public.dim_channel.channel_group` joined on `channel_key`: `CASE WHEN channel_id = '' THEN 'Unknown' WHEN LOWER(channel_id) = 'web' THEN 'Web' WHEN LOWER(channel_id) = 'wap' THEN 'Mobile' ELSE 'Other' END`. `channel_key` is set in `warehouse_loader.fact_transaction_base` where `LOWER(TRIM(dim_channel.channel_id)) = LOWER(TRIM(raw_import_cache.transaction.Channel_cd))`; unmatched codes use the `channel_id = ''` (Unknown) row. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | channel | varchar(10) | Channel group | Mobile | Derived | [#L163](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L163) | [lookup] `dim_channel.channel_group`. One of Unknown, Web, Mobile, Other. |

</details>

## 027. `channel_ungrouped`

```mermaid
flowchart TB
  n0["`raw_import_cache.transaction`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_channel` joined to `public.fact_transaction`. Value column: `public.dim_channel.channel_name`.

<details>
<summary>Lineage table for channel_ungrouped</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transaction` | 1 row / transaction_guid | Channel_cd | varchar(40) | Purchase channel code | WAP | Backend | [#L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L4); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] From `tblTransaction.Channel_cd`. |
| `public.fact_transaction` | 1 row / transaction_guid | channel_name | varchar(40) | Channel name | WAP | Backend | [#L348-L349](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L348-L349) | [lookup] `public.dim_channel.channel_name` joined on `channel_key`. Inserted as `MIN(TRIM(channel_cd))` per `LOWER(TRIM(channel_cd))` and fixed at first insert. `channel_key` is set in `warehouse_loader.fact_transaction_base` where `LOWER(TRIM(dim_channel.channel_id)) = LOWER(TRIM(raw_import_cache.transaction.Channel_cd))`; unmatched codes use the `channel_id = ''` (Unknown) row. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | channel_ungrouped | varchar(40) | Channel name | WAP | Backend | [#L164](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L164) | [lookup] `dim_channel.channel_name`. |

</details>

## 028. `filmid_child`

```mermaid
flowchart TB
  n0["`raw_import_cache.movieDetail`"]
  n1["`raw_import_cache.movieDetailDeleted`"]
  n2["`raw_import_cache.transactionPerformanceAttribute`"]
  n3["`public.fact_transaction`"]
  n4["`analytics.transactions_data_source`"]
  n0 --> n3
  n1 --> n3
  n2 --> n3
  n3 --> n4
```

**Notes:** `public.dim_movie` joins to `public.fact_transaction`. The transaction's movie comes from `raw_import_cache.transactionPerformanceAttribute.Movie_detail_id`, which selects the dimension row; the value is `public.dim_movie.movie_id`. Active and deleted movie-detail snapshots (and showtime placeholders) populate the movie dimension; unmatched transactions use the Unknown row and return NULL. Value column: `public.dim_movie.movie_id`.

<details>
<summary>Lineage table for filmid_child</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.movieDetail` | 1 row / movie_detail_id | movie_detail_id | int | Active movie key for the dimension row | 246472 | Backend | [#L2](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_movieDetail.sql#L2); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_movieDetail.sql#L4-L6) | [passthrough] Full daily snapshot of `movie_detail`. |
| `raw_import_cache.movieDetailDeleted` | 1 row / movie_detail_id | movie_detail_id | int | Deleted movie key for the dimension row | 246472 | Backend | [#L2](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_movieDetailDeleted.sql#L2); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_movieDetailDeleted.sql#L4-L6) | [passthrough] Full daily snapshot of `Movie_Detail_Deleted`. |
| `raw_import_cache.transactionPerformanceAttribute` | 1 row / transaction_guid + Perf_id | Movie_detail_id | int | Movie id on the transaction (matched to the dimension) | 246472 | Backend | [#L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionPerformanceAttribute.sql#L4); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionPerformanceAttribute.sql#L19-L21) | [passthrough] From MSSQL `tblTransaction_PerformanceAttribute.Movie_detail_id`. |
| `public.fact_transaction` | 1 row / transaction_guid | movie_id | int | Child movie id | 246472 | Backend | [#L346-L347](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L346-L347) | [lookup] `public.dim_movie.movie_id` joined on `movie_key`. Dimension IDs come from movieDetail, movieDetailDeleted and showtime placeholders. `movie_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Movie_detail_id = dim_movie.movie_id`; unmatched rows use the Unknown row (`movie_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | filmid_child | int | Child movie id | 246472 | Backend | [#L165](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L165) | [lookup] `dim_movie.movie_id`. NULL for the Unknown movie. |

</details>

## 029. `filmname_child`

```mermaid
flowchart TB
  n0["`raw_import_cache.movieDetail`"]
  n1["`raw_import_cache.movieDetailDeleted`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
```

**Notes:** `public.dim_movie` joins `public.fact_transaction`. Active `raw_import_cache.movieDetail` is primary; `raw_import_cache.movieDetailDeleted` is fallback. Movies seen only in `raw_import_cache.showtime` / `showtimeTMS` get the placeholder title `Unknown Title (Movie ID <id>)`. Value column: `public.dim_movie.movie_title`.

<details>
<summary>Lineage table for filmname_child</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.movieDetail` | 1 row / movie_detail_id | title | varchar(400) | Active movie title | Street Fighter (2026) | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_movieDetail.sql#L3); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_movieDetail.sql#L4-L6) | [passthrough] Full daily snapshot of `movie_detail`. |
| `raw_import_cache.movieDetailDeleted` | 1 row / movie_detail_id | title | varchar(400) | Deleted movie title | Street Fighter (2026) | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_movieDetailDeleted.sql#L3); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_movieDetailDeleted.sql#L4-L6) | [passthrough] Full daily snapshot of `Movie_Detail_Deleted`. |
| `public.fact_transaction` | 1 row / transaction_guid | movie_title | varchar(400) | Child movie title | Street Fighter (2026) | Backend | [#L346-L347](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L346-L347) | [lookup] `public.dim_movie.movie_title` joined on `movie_key`. `movieDetail.title` overrides `movieDetailDeleted.title`; showtime-only movies get `Unknown Title (Movie ID <id>)`. `movie_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Movie_detail_id = dim_movie.movie_id`; unmatched rows use the Unknown row (`movie_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | filmname_child | varchar(400) | Child title | Street Fighter (2026) | Backend | [#L166](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L166) | [lookup] `dim_movie.movie_title`. |

</details>

## 030. `filmid_parent`

```mermaid
flowchart TB
  n0["`raw_import_cache.movieDetail`"]
  n1["`raw_import_cache.movieDetailDeleted`"]
  n2["`raw_import_cache.movieParentOverride`"]
  n3["`public.fact_transaction`"]
  n4["`analytics.transactions_data_source`"]
  n0 --> n3
  n1 --> n3
  n2 --> n3
  n3 --> n4
```

**Notes:** `public.dim_movie` joins `public.fact_transaction`. Any `movieParentOverride` row wins (an override with a NULL parent maps the movie to itself); without an override, DataEng matches a title prefix and release date, and if nothing matches it uses the child movie ID. Value column: `public.dim_movie.movie_parent_id`. Temporary ETL tables excluded from the flow: `#movie_titles`, `#movie_parent_override` and `#movie_parent` (parent matching runs on `public.dim_movie` titles and release dates from all sources). The parent update applies only when the chosen parent ID exists in `public.dim_movie`; an override with a NULL parent maps to itself.

<details>
<summary>Lineage table for filmid_parent</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.movieDetail` | 1 row / movie_detail_id | movie_detail_id; title; date_released | int; varchar(400); timestamp | Active movie master | 246472; Street Fighter (2026); 2026-10-16 00:00:00 | Backend | [warehouse_raw_import_cache_movieDetail.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_movieDetail.sql); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_movieDetail.sql#L4-L6) | [passthrough] Full daily snapshot of `movie_detail`. |
| `raw_import_cache.movieDetailDeleted` | 1 row / movie_detail_id | movie_detail_id; title; date_released | int; varchar(400); timestamp | Deleted movie master | (as above) | Backend | [warehouse_raw_import_cache_movieDetailDeleted.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_movieDetailDeleted.sql); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_movieDetailDeleted.sql#L4-L6) | [passthrough] Full daily snapshot of `Movie_Detail_Deleted`. |
| `raw_import_cache.movieParentOverride` | 1 row / movie_id | movie_id; movie_parent_id | int; int | Manual parent override | 247001; 246990 | Backend |  | [passthrough] No extract or copy SQL in the repo; prd has 851 rows. |
| `public.fact_transaction` | 1 row / transaction_guid | movie_parent_id | varchar(32) | Parent movie id | 246472 | Derived | [#L346-L347](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L346-L347) | [lookup/conditional] `public.dim_movie.movie_parent_id` joined on `movie_key`. `COALESCE(override parent (a NULL override parent means self), dim_movie row with the same release date whose year-stripped title is an ILIKE prefix of the child title and a different id, child id)`; applied only when that parent id exists in `dim_movie`. `movie_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Movie_detail_id = dim_movie.movie_id`; unmatched rows use the Unknown row (`movie_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | filmid_parent | varchar(32) | Parent movie id | 246472 | Derived | [#L167](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L167) | [lookup] `dim_movie.movie_parent_id`. |

</details>

## 031. `filmname_parent`

```mermaid
flowchart TB
  n0["`raw_import_cache.movieDetail`"]
  n1["`raw_import_cache.movieDetailDeleted`"]
  n2["`raw_import_cache.movieParentOverride`"]
  n3["`public.fact_transaction`"]
  n4["`analytics.transactions_data_source`"]
  n0 --> n3
  n1 --> n3
  n2 --> n3
  n3 --> n4
```

**Notes:** `public.dim_movie` joins `public.fact_transaction`. Any `movieParentOverride` row selects the parent ID (an override with a NULL parent maps the movie to itself); without an override, DataEng matches a title prefix and release date, then defaults to the child movie. Deleted details and showtime placeholders cover missing active details. Value column: `public.dim_movie.movie_parent_title`. Temporary ETL tables excluded from the flow: `#movie_titles`, `#movie_parent_override` and `#movie_parent` (parent matching runs on `public.dim_movie` titles and release dates from all sources). The parent update applies only when the chosen parent ID exists in `public.dim_movie`; an override with a NULL parent maps to itself.

<details>
<summary>Lineage table for filmname_parent</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.movieDetail` | 1 row / movie_detail_id | movie_detail_id; title; date_released | int; varchar(400); timestamp | Active movie master | 246472; Street Fighter (2026); 2026-10-16 00:00:00 | Backend | [warehouse_raw_import_cache_movieDetail.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_movieDetail.sql); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_movieDetail.sql#L4-L6) | [passthrough] Full daily snapshot of `movie_detail`. |
| `raw_import_cache.movieDetailDeleted` | 1 row / movie_detail_id | movie_detail_id; title; date_released | int; varchar(400); timestamp | Deleted movie master | (as above) | Backend | [warehouse_raw_import_cache_movieDetailDeleted.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_movieDetailDeleted.sql); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_movieDetailDeleted.sql#L4-L6) | [passthrough] Full daily snapshot of `Movie_Detail_Deleted`. |
| `raw_import_cache.movieParentOverride` | 1 row / movie_id | movie_id; movie_parent_id | int; int | Manual parent override | 247001; 246990 | Backend |  | [passthrough] No extract or copy SQL in the repo; prd has 851 rows. |
| `public.fact_transaction` | 1 row / transaction_guid | movie_parent_title | varchar(400) | Parent movie title | Street Fighter (2026) | Derived | [#L346-L347](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L346-L347) | [lookup/conditional] `public.dim_movie.movie_parent_title` joined on `movie_key`; the parent row's full `movie_title`, chosen by the same parent rule as 030. `movie_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Movie_detail_id = dim_movie.movie_id`; unmatched rows use the Unknown row (`movie_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | filmname_parent | varchar(400) | Parent title | Street Fighter (2026) | Derived | [#L168](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L168) | [lookup] `dim_movie.movie_parent_title`. |

</details>

## 032. `releasedate`

```mermaid
flowchart TB
  n0["`raw_import_cache.movieDetail`"]
  n1["`raw_import_cache.movieDetailDeleted`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
```

**Notes:** `public.dim_movie` joins `public.fact_transaction`. Active `movieDetail` is primary; `movieDetailDeleted` supplies the release date when no active detail exists. Value column: `public.dim_movie.movie_release_date`.

<details>
<summary>Lineage table for releasedate</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.movieDetail` | 1 row / movie_detail_id | date_released | timestamp | Active movie release date | 2026-10-16 00:00:00 | Backend | [#L17](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_movieDetail.sql#L17); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_movieDetail.sql#L4-L6) | [passthrough] Full daily snapshot of `movie_detail`. |
| `raw_import_cache.movieDetailDeleted` | 1 row / movie_detail_id | date_released | timestamp | Deleted movie release date | 2026-10-16 00:00:00 | Backend | [#L17](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_movieDetailDeleted.sql#L17); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_movieDetailDeleted.sql#L4-L6) | [passthrough] Full daily snapshot of `Movie_Detail_Deleted`. |
| `public.fact_transaction` | 1 row / transaction_guid | movie_release_date | date | Child release date | 2026-10-16 | Backend | [#L346-L347](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L346-L347) | [lookup] `public.dim_movie.movie_release_date` joined on `movie_key`. `movieDetail.date_released` overrides `movieDetailDeleted.date_released`; NULL for showtime placeholders and the Unknown movie. `movie_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Movie_detail_id = dim_movie.movie_id`; unmatched rows use the Unknown row (`movie_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | releasedate | date | Child release date | 2026-10-16 | Backend | [#L169](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L169) | [lookup] `dim_movie.movie_release_date`. |

</details>

## 033. `movie_tms_id`

```mermaid
flowchart TB
  n0["`raw_import_cache.movieDetail`"]
  n1["`raw_import_cache.movieDetailDeleted`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
```

**Notes:** `public.dim_movie` joins `public.fact_transaction`. Active `movieDetail` is primary; `movieDetailDeleted` supplies the TMS ID when no active detail exists. Value column: `public.dim_movie.movie_tms_id`.

<details>
<summary>Lineage table for movie_tms_id</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.movieDetail` | 1 row / movie_detail_id | tms_movie_id | integer | TMS movie id (active movies) | 345419 | Third-party | [#L37](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_movieDetail.sql#L37); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_movieDetail.sql#L4-L6) | [passthrough] MSSQL `movie_detail.tms_movie_id`; copy is DELETE + COPY full table. |
| `raw_import_cache.movieDetailDeleted` | 1 row / movie_detail_id | tms_movie_id | integer | TMS movie id (deleted movies) | 345419 | Third-party | [#L37](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_movieDetailDeleted.sql#L37); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_movieDetailDeleted.sql#L4-L6) | [passthrough] MSSQL `Movie_Detail_Deleted.tms_movie_id`; copy is DELETE + COPY full table. |
| `public.fact_transaction` | 1 row / transaction_guid | movie_tms_id | integer | TMS movie id | 345419 | Third-party | [#L346-L347](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L346-L347) | [lookup] `public.dim_movie.movie_tms_id` joined on `movie_key`. `movieDetail.tms_movie_id` overrides `movieDetailDeleted.tms_movie_id`; NULL for showtime placeholders. `movie_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Movie_detail_id = dim_movie.movie_id`; unmatched rows use the Unknown row (`movie_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | movie_tms_id | int | Movie TMS id | 345419 | Third-party | [#L170](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L170) | [lookup] `ft.movie_key = dim_movie.movie_key` (L346-347); selects `film.movie_tms_id`. |

</details>

## 034. `chainname`

```mermaid
flowchart TB
  n0["`raw_import_cache.chain`"]
  n1["`raw_import_cache.theater`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
```

**Notes:** `public.dim_chain` joins to `public.fact_transaction`. `raw_import_cache.chain` is the primary source. If a chain is absent there, the dimension load uses the theater record’s chain value for both the chain ID and fallback chain name. Value column: `public.dim_chain.chain_name`. `public.dim_theater` is a side lookup joined to the fact. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for chainname</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.chain` | 1 row / chainid | chain_name | varchar(50) | Chain name | Consolidated Theatres | Backend | [#L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_chain.sql#L4); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_chain.sql#L4-L6) | [passthrough] MSSQL `Chain.chain_name`; DELETE + COPY. |
| `raw_import_cache.theater` | 1 row / Theater_pkey per update | Chain_id |  | Theater chain code (dim_theater chain_key match; fallback chain ID and name) |  | Backend | [#L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/theater.sql#L4); [#L20-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/theater.sql#L20-L22) | [conditional] If the chain is absent from `raw_import_cache.chain`, `dimChain.sql` uses `TRIM(Chain_id)` for chain_id and chain_name. |
| `public.fact_transaction` | 1 row / transaction_guid | chain_name | varchar(200) | Chain name | Consolidated Theatres | Backend | [#L350-L351](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L350-L351) | [lookup] `public.dim_chain.chain_name` joined on `chain_key`. New chains insert untrimmed `chain_name`; updates write `TRIM(chain_name)`; chains seen only in theater get `TRIM(Chain_id)`. `chain_key` is copied in `warehouse_loader.fact_transaction_base` from the matched `dim_theater` version (whose `chain_key` comes from `raw_import_cache.theater.Chain_id = dim_chain.chain_id`); unmatched theaters use the Unknown theater row's chain key. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | chainname | varchar(200) | Chain name | Consolidated Theatres | Backend | [#L171](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L171) | [lookup] `ft.chain_key = dim_chain.chain_key` (L350-351); selects `chain.chain_name AS ChainName`. |

</details>

## 035. `chainid`

```mermaid
flowchart TB
  n0["`raw_import_cache.chain`"]
  n1["`raw_import_cache.theater`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
```

**Notes:** `public.dim_chain` joins to `public.fact_transaction`. `raw_import_cache.chain` is primary; the theater source provides the chain ID when the chain row is absent. Value column: `public.dim_chain.chain_id`. `public.dim_theater` is a side lookup joined to the fact. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for chainid</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.chain` | 1 row / chainid | chainid | varchar(10) | Chain code | CONS | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_chain.sql#L3); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_chain.sql#L4-L6) | [passthrough] MSSQL `Chain.chainid`; DELETE + COPY. |
| `raw_import_cache.theater` | 1 row / Theater_pkey per update | Chain_id |  | Theater chain code (dim_theater chain_key match; fallback chain ID and name) |  | Backend | [#L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/theater.sql#L4); [#L20-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/theater.sql#L20-L22) | [conditional] If the chain is absent from `raw_import_cache.chain`, `dimChain.sql` uses `TRIM(Chain_id)` for chain_id and chain_name. |
| `public.fact_transaction` | 1 row / transaction_guid | chain_id | varchar(10) | Chain code | CONS | Backend | [#L350-L351](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L350-L351) | [lookup] `public.dim_chain.chain_id` joined on `chain_key`. `TRIM(chain.chainid)`; chains seen only in theater get `TRIM(theater.Chain_id)`. `chain_key` is copied in `warehouse_loader.fact_transaction_base` from the matched `dim_theater` version (whose `chain_key` comes from `raw_import_cache.theater.Chain_id = dim_chain.chain_id`); unmatched theaters use the Unknown theater row's chain key. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | chainid | varchar(10) | Chain code | CONS | Backend | [#L172](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L172) | [lookup] `ft.chain_key = dim_chain.chain_key` (L350-351); selects `chain.chain_id AS ChainID`. |

</details>

## 036. `pos_vendor`

```mermaid
flowchart TB
  n0["`raw_import_cache.chain`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_chain` joined to `public.fact_transaction`. Source: `raw_import_cache.chain`. Value column: `public.dim_chain.point_of_sale_vendor`. `public.dim_theater` is a side lookup joined into `public.fact_transaction`; it is omitted from the flow and lineage rows. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for pos_vendor</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.chain` | 1 row / chainid | pos_vendor | varchar(50) | POS vendor | Vista | Backend | [#L7](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_chain.sql#L7); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_chain.sql#L4-L6) | [passthrough] MSSQL `Chain.pos_vendor`; DELETE + COPY. |
| `public.fact_transaction` | 1 row / transaction_guid | point_of_sale_vendor | varchar(50) | POS vendor | Vista | Backend | [#L350-L351](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L350-L351) | [lookup] `public.dim_chain.point_of_sale_vendor` joined on `chain_key`. `chain.pos_vendor` on insert and update; NULL for chains seen only in theater. `chain_key` is copied in `warehouse_loader.fact_transaction_base` from the matched `dim_theater` version (whose `chain_key` comes from `raw_import_cache.theater.Chain_id = dim_chain.chain_id`); unmatched theaters use the Unknown theater row's chain key. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | pos_vendor | varchar(50) | POS vendor | Vista | Backend | [#L173](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L173) | [lookup] `ft.chain_key = dim_chain.chain_key` (L350-351); selects `chain.point_of_sale_vendor AS POS_Vendor`. |

</details>

## 037. `awards_program_name`

```mermaid
flowchart TB
  n0["`raw_import_cache.chain`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_chain` joined to `public.fact_transaction`. Source: `raw_import_cache.chain`. Value column: `public.dim_chain.awards_program_name`. `public.dim_theater` is a side lookup joined into `public.fact_transaction`; it is omitted from the flow and lineage rows. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for awards_program_name</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.chain` | 1 row / chainid | Program_nm | varchar(80) | Loyalty program name | VIP Rewards | Backend | [#L8](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_chain.sql#L8); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_chain.sql#L4-L6) | [passthrough] MSSQL `Chain.Program_nm`; DELETE + COPY. |
| `public.fact_transaction` | 1 row / transaction_guid | awards_program_name | varchar(320) | Loyalty program name | VIP Rewards | Backend | [#L350-L351](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L350-L351) | [lookup] `public.dim_chain.awards_program_name` joined on `chain_key`. `chain.Program_nm` on insert and update. `chain_key` is copied in `warehouse_loader.fact_transaction_base` from the matched `dim_theater` version (whose `chain_key` comes from `raw_import_cache.theater.Chain_id = dim_chain.chain_id`); unmatched theaters use the Unknown theater row's chain key. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | awards_program_name | varchar(320) | Loyalty program name | VIP Rewards | Backend | [#L174](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L174) | [lookup] `ft.chain_key = dim_chain.chain_key` (L350-351); selects `chain.awards_program_name`. |

</details>

## 038. `theater_id`

```mermaid
flowchart TB
  n0["`raw_import_cache.theater`"]
  n1["`raw_import_cache.transactionPerformanceAttribute`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
```

**Notes:** `public.dim_theater` joined to `public.fact_transaction`. `raw_import_cache.transactionPerformanceAttribute.Theater_pkey` selects the theater version valid at transaction create time (Type-2 dimension). Value column: `public.dim_theater.theater_id`. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for theater_id</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.theater` | 1 row / Theater_pkey per update | Theater_pkey | integer | Theater id | 8818 | Backend | [#L2](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/theater.sql#L2); [#L20-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/theater.sql#L20-L22) | [passthrough] MSSQL `tblTheater.Theater_pkey`, hourly create/update window; copy delete-window + insert. |
| `raw_import_cache.transactionPerformanceAttribute` | 1 row / transaction_guid + Perf_id | Theater_pkey | integer | Theater id on the transaction (matched to the dimension) | 8818 | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionPerformanceAttribute.sql#L3); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionPerformanceAttribute.sql#L19-L21) | [passthrough] From MSSQL `tblTransaction_PerformanceAttribute.Theater_pkey`. |
| `public.fact_transaction` | 1 row / transaction_guid | theater_id | integer | Theater id | 8818 | Backend | [#L352-L353](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L352-L353) | [lookup] `public.dim_theater.theater_id` joined on `theater_key`. Natural key of the Type-2 dimension; a tracked change creates a new dimension version, so the value is as of the version valid at transaction create time. `theater_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Theater_pkey = dim_theater.theater_id` and `transaction.Create_dm` is in [`effective_datetime`, `expiration_datetime`); unmatched rows use the Unknown theater row (`theater_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | theater_id | int | Theater id | 8818 | Backend | [#L175](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L175) | [lookup] `ft.theater_key = dim_theater.theater_key` (L352-353); value as of the theater version valid at transaction create time. |

</details>

## 039. `theater_code`

```mermaid
flowchart TB
  n0["`raw_import_cache.theater`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_theater` joined to `public.fact_transaction`. Value column: `public.dim_theater.theater_code`. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for theater_code</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.theater` | 1 row / Theater_pkey per update | Theater_id | varchar(20) | Theater code | AAVJM | Backend | [#L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/theater.sql#L20); [#L20-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/theater.sql#L20-L22) | [passthrough] MSSQL `tblTheater.Theater_id`, hourly create/update window; copy delete-window + insert. |
| `public.fact_transaction` | 1 row / transaction_guid | theater_code | varchar(10) | Theater code | AAVJM | Backend | [#L352-L353](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L352-L353) | [lookup] `public.dim_theater.theater_code` joined on `theater_key`. Type-2 tracked: a change creates a new dimension version, so the value is as of the version valid at transaction create time. `theater_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Theater_pkey = dim_theater.theater_id` and `transaction.Create_dm` is in [`effective_datetime`, `expiration_datetime`); unmatched rows use the Unknown theater row (`theater_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | theater_code | varchar(10) | Theater code | AAVJM | Backend | [#L176](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L176) | [lookup] `ft.theater_key = dim_theater.theater_key` (L352-353); value as of the theater version valid at transaction create time. |

</details>

## 040. `theater_name`

```mermaid
flowchart TB
  n0["`raw_import_cache.theater`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_theater` joined to `public.fact_transaction`. Value column: `public.dim_theater.theater_name`. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for theater_name</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.theater` | 1 row / Theater_pkey per update | Theater_nm | varchar(100) | Theater name | Maya Salinas 14 Cinemas | Backend | [#L5](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/theater.sql#L5); [#L20-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/theater.sql#L20-L22) | [passthrough] MSSQL `tblTheater.Theater_nm`, hourly create/update window; copy delete-window + insert. |
| `public.fact_transaction` | 1 row / transaction_guid | theater_name | varchar(200) | Theater name | Maya Salinas 14 Cinemas | Backend | [#L352-L353](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L352-L353) | [lookup] `public.dim_theater.theater_name` joined on `theater_key`. Type-2 tracked: a change creates a new dimension version, so the value is as of the version valid at transaction create time. `theater_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Theater_pkey = dim_theater.theater_id` and `transaction.Create_dm` is in [`effective_datetime`, `expiration_datetime`); unmatched rows use the Unknown theater row (`theater_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | theater_name | varchar(200) | Theater name | Maya Salinas 14 Cinemas | Backend | [#L177](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L177) | [lookup] `ft.theater_key = dim_theater.theater_key` (L352-353); value as of the theater version valid at transaction create time. |

</details>

## 041. `pdi_id`

```mermaid
flowchart TB
  n0["`raw_import_cache.theater`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_theater` joined to `public.fact_transaction`. Value column: `public.dim_theater.pdi_id`. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for pdi_id</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.theater` | 1 row / Theater_pkey per update | Pdiid | varchar(12) | PDI id | AAVJM | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/theater.sql#L3); [#L20-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/theater.sql#L20-L22) | [passthrough] MSSQL `tblTheater.Pdiid`, hourly create/update window; copy delete-window + insert. |
| `public.fact_transaction` | 1 row / transaction_guid | pdi_id | varchar(6) | PDI id | AAVJM | Backend | [#L352-L353](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L352-L353) | [lookup] `public.dim_theater.pdi_id` joined on `theater_key`. Type-2 tracked: a change creates a new dimension version, so the value is as of the version valid at transaction create time. `theater_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Theater_pkey = dim_theater.theater_id` and `transaction.Create_dm` is in [`effective_datetime`, `expiration_datetime`); unmatched rows use the Unknown theater row (`theater_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | pdi_id | varchar(6) | PDI id | AAVJM | Backend | [#L178](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L178) | [lookup] `ft.theater_key = dim_theater.theater_key` (L352-353); value as of the theater version valid at transaction create time. |

</details>

## 042. `pos_theater_id`

```mermaid
flowchart TB
  n0["`raw_import_cache.theater`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_theater` joined to `public.fact_transaction`. Value column: `public.dim_theater.point_of_sale_theater_id`. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for pos_theater_id</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.theater` | 1 row / Theater_pkey per update | POS_theater_id | varchar(40) | POS theater id | AAVJM_LIVE | Backend | [#L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/theater.sql#L6); [#L20-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/theater.sql#L20-L22) | [passthrough] MSSQL `tblTheater.POS_theater_id`, hourly create/update window; copy delete-window + insert. |
| `public.fact_transaction` | 1 row / transaction_guid | point_of_sale_theater_id | varchar(20) | POS theater id | AAVJM_LIVE | Backend | [#L352-L353](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L352-L353) | [lookup] `public.dim_theater.point_of_sale_theater_id` joined on `theater_key`. Type-2 tracked: a change creates a new dimension version, so the value is as of the version valid at transaction create time. `theater_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Theater_pkey = dim_theater.theater_id` and `transaction.Create_dm` is in [`effective_datetime`, `expiration_datetime`); unmatched rows use the Unknown theater row (`theater_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | pos_theater_id | varchar(20) | POS theater id | AAVJM_LIVE | Backend | [#L179](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L179) | [lookup] `ft.theater_key = dim_theater.theater_key` (L352-353); value as of the theater version valid at transaction create time. |

</details>

## 043. `latitude`

```mermaid
flowchart TB
  n0["`raw_import_cache.theater`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_theater` joins `public.fact_transaction`. The type-1 update writes the latest non-zero latitude from the theater's `raw_import_cache.theater` history (zeros treated as NULL) to every theater version, so the value is not point-in-time; a theater with only zero values gets NULL. Value column: `public.dim_theater.latitude`. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for latitude</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.theater` | 1 row / Theater_pkey per update | Lat_rl | real | Latitude | 34.10 | Backend | [#L7](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/theater.sql#L7); [#L20-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/theater.sql#L20-L22) | [passthrough] MSSQL `tblTheater.Lat_rl`, hourly create/update window. |
| `public.fact_transaction` | 1 row / transaction_guid | latitude | real | Latitude | 34.10 | Backend | [#L352-L353](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L352-L353) | [lookup] `public.dim_theater.latitude` joined on `theater_key`. Type-1: the latest non-zero value (zeros are treated as NULL) in the theater's `raw_import_cache.theater` history is written to every version, so it is not point-in-time. `theater_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Theater_pkey = dim_theater.theater_id` and `transaction.Create_dm` is in [`effective_datetime`, `expiration_datetime`); unmatched rows use the Unknown theater row (`theater_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | latitude | real | Latitude | 34.10 | Backend | [#L180](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L180) | [lookup] `ft.theater_key = dim_theater.theater_key` (L352-353). Latest type-1 value, not point-in-time. |

</details>

## 044. `longitude`

```mermaid
flowchart TB
  n0["`raw_import_cache.theater`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_theater` joins `public.fact_transaction`. The type-1 update writes the latest non-zero longitude from the theater's `raw_import_cache.theater` history (zeros treated as NULL) to every theater version, so the value is not point-in-time; a theater with only zero values gets NULL. Value column: `public.dim_theater.longitude`. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for longitude</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.theater` | 1 row / Theater_pkey per update | Long_rl | real | Longitude | -118.34 | Backend | [#L8](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/theater.sql#L8); [#L20-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/theater.sql#L20-L22) | [passthrough] MSSQL `tblTheater.Long_rl`, hourly create/update window. |
| `public.fact_transaction` | 1 row / transaction_guid | longitude | real | Longitude | -118.34 | Backend | [#L352-L353](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L352-L353) | [lookup] `public.dim_theater.longitude` joined on `theater_key`. Type-1: the latest non-zero value (zeros are treated as NULL) in the theater's `raw_import_cache.theater` history is written to every version, so it is not point-in-time. `theater_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Theater_pkey = dim_theater.theater_id` and `transaction.Create_dm` is in [`effective_datetime`, `expiration_datetime`); unmatched rows use the Unknown theater row (`theater_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | longitude | real | Longitude | -118.34 | Backend | [#L181](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L181) | [lookup] `ft.theater_key = dim_theater.theater_key` (L352-353). Latest type-1 value, not point-in-time. |

</details>

## 045. `point_of_sale_id`

```mermaid
flowchart TB
  n0["`raw_import_cache.theater`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_theater` joined to `public.fact_transaction`. Value column: `public.dim_theater.point_of_sale_id`. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for point_of_sale_id</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.theater` | 1 row / Theater_pkey per update | POS_id | smallint | POS id | 29 | Backend | [#L9](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/theater.sql#L9); [#L20-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/theater.sql#L20-L22) | [passthrough] MSSQL `tblTheater.POS_id`, hourly create/update window; copy delete-window + insert. |
| `public.fact_transaction` | 1 row / transaction_guid | point_of_sale_id | smallint | POS id | 29 | Backend | [#L352-L353](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L352-L353) | [lookup] `public.dim_theater.point_of_sale_id` joined on `theater_key`. Type-2 tracked: a change creates a new dimension version, so the value is as of the version valid at transaction create time. `theater_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Theater_pkey = dim_theater.theater_id` and `transaction.Create_dm` is in [`effective_datetime`, `expiration_datetime`); unmatched rows use the Unknown theater row (`theater_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | point_of_sale_id | smallint | POS id | 29 | Backend | [#L182](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L182) | [lookup] `ft.theater_key = dim_theater.theater_key` (L352-353); value as of the theater version valid at transaction create time. |

</details>

## 046. `address_1`

```mermaid
flowchart TB
  n0["`raw_import_cache.theater`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_theater` joins `public.fact_transaction`. The type-1 update writes the latest non-null address from the theater's `raw_import_cache.theater` history to every theater version, so the value is not point-in-time (an empty string counts as a value). Value column: `public.dim_theater.address_1`. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for address_1</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.theater` | 1 row / Theater_pkey per update | Address1_nm | varchar(100) | Address 1 | 123 Main St | Backend | [#L16](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/theater.sql#L16); [#L20-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/theater.sql#L20-L22) | [passthrough] MSSQL `tblTheater.Address1_nm`, hourly create/update window. |
| `public.fact_transaction` | 1 row / transaction_guid | address_1 | varchar(200) | Address 1 | 123 Main St | Backend | [#L352-L353](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L352-L353) | [lookup] `public.dim_theater.address_1` joined on `theater_key`. Type-1: the latest non-null value in the theater's `raw_import_cache.theater` history is written to every version, so it is not point-in-time. `theater_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Theater_pkey = dim_theater.theater_id` and `transaction.Create_dm` is in [`effective_datetime`, `expiration_datetime`); unmatched rows use the Unknown theater row (`theater_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | address_1 | varchar(200) | Address 1 | 123 Main St | Backend | [#L183](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L183) | [lookup] `ft.theater_key = dim_theater.theater_key` (L352-353). Latest type-1 value, not point-in-time. |

</details>

## 047. `address_2`

```mermaid
flowchart TB
  n0["`raw_import_cache.theater`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_theater` joins `public.fact_transaction`. The type-1 update writes the latest non-null address from the theater's `raw_import_cache.theater` history to every theater version, so the value is not point-in-time (an empty string counts as a value). Value column: `public.dim_theater.address_2`. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for address_2</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.theater` | 1 row / Theater_pkey per update | Address2_nm | varchar(100) | Address 2 | Suite 200 | Backend | [#L17](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/theater.sql#L17); [#L20-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/theater.sql#L20-L22) | [passthrough] MSSQL `tblTheater.Address2_nm`, hourly create/update window. |
| `public.fact_transaction` | 1 row / transaction_guid | address_2 | varchar(200) | Address 2 | Suite 200 | Backend | [#L352-L353](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L352-L353) | [lookup] `public.dim_theater.address_2` joined on `theater_key`. Type-1: the latest non-null value in the theater's `raw_import_cache.theater` history is written to every version, so it is not point-in-time. `theater_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Theater_pkey = dim_theater.theater_id` and `transaction.Create_dm` is in [`effective_datetime`, `expiration_datetime`); unmatched rows use the Unknown theater row (`theater_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | address_2 | varchar(200) | Address 2 | Suite 200 | Backend | [#L184](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L184) | [lookup] `ft.theater_key = dim_theater.theater_key` (L352-353). Latest type-1 value, not point-in-time. |

</details>

## 048. `city_name`

```mermaid
flowchart TB
  n0["`raw_import_cache.theater`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_theater` joins `public.fact_transaction`. The type-1 update writes the latest non-null city from the theater's `raw_import_cache.theater` history to every theater version, so the value is not point-in-time. Value column: `public.dim_theater.city_name`. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for city_name</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.theater` | 1 row / Theater_pkey per update | City_nm | varchar(80) | City | Los Angeles | Backend | [#L12](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/theater.sql#L12); [#L20-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/theater.sql#L20-L22) | [passthrough] MSSQL `tblTheater.City_nm`, hourly create/update window. |
| `public.fact_transaction` | 1 row / transaction_guid | city_name | varchar(160) | City | Los Angeles | Backend | [#L352-L353](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L352-L353) | [lookup] `public.dim_theater.city_name` joined on `theater_key`. Type-1: the latest non-null value in the theater's `raw_import_cache.theater` history is written to every version, so it is not point-in-time. `theater_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Theater_pkey = dim_theater.theater_id` and `transaction.Create_dm` is in [`effective_datetime`, `expiration_datetime`); unmatched rows use the Unknown theater row (`theater_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | city_name | varchar(160) | City | Los Angeles | Backend | [#L185](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L185) | [lookup] `ft.theater_key = dim_theater.theater_key` (L352-353). Latest type-1 value, not point-in-time. |

</details>

## 049. `state_code`

```mermaid
flowchart TB
  n0["`raw_import_cache.theater`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_theater` joins `public.fact_transaction`. The type-1 update writes the latest non-null state from the theater's `raw_import_cache.theater` history to every theater version, so the value is not point-in-time. Value column: `public.dim_theater.state_code`. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for state_code</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.theater` | 1 row / Theater_pkey per update | State_cd | varchar(4) | State code | CA | Backend | [#L13](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/theater.sql#L13); [#L20-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/theater.sql#L20-L22) | [passthrough] MSSQL `tblTheater.State_cd`, hourly create/update window. |
| `public.fact_transaction` | 1 row / transaction_guid | state_code | varchar(2) | State code | CA | Backend | [#L352-L353](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L352-L353) | [lookup] `public.dim_theater.state_code` joined on `theater_key`. Type-1: the latest non-null value in the theater's `raw_import_cache.theater` history is written to every version, so it is not point-in-time. `theater_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Theater_pkey = dim_theater.theater_id` and `transaction.Create_dm` is in [`effective_datetime`, `expiration_datetime`); unmatched rows use the Unknown theater row (`theater_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | state_code | varchar(2) | State code | CA | Backend | [#L186](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L186) | [lookup] `ft.theater_key = dim_theater.theater_key` (L352-353). Latest type-1 value, not point-in-time. |

</details>

## 050. `zip_code`

```mermaid
flowchart TB
  n0["`raw_import_cache.theater`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_theater` joins `public.fact_transaction`. The type-1 update writes the latest non-null ZIP from the theater's `raw_import_cache.theater` history to every theater version, so the value is not point-in-time. Value column: `public.dim_theater.zip_code`. The initial insert stores `TRIM(UPPER(Zip_cd))`; the type-1 update writes the raw latest value. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for zip_code</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.theater` | 1 row / Theater_pkey per update | Zip_cd | varchar(20) | ZIP code | 90028 | Backend | [#L14](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/theater.sql#L14); [#L20-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/theater.sql#L20-L22) | [passthrough] MSSQL `tblTheater.Zip_cd`, hourly create/update window. |
| `public.fact_transaction` | 1 row / transaction_guid | zip_code | varchar(10) | ZIP code | 90028 | Backend | [#L352-L353](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L352-L353) | [lookup] `public.dim_theater.zip_code` joined on `theater_key`. Type-1: the latest non-null value in the theater's `raw_import_cache.theater` history is written to every version, so it is not point-in-time. The initial insert applies `TRIM(UPPER(Zip_cd))`; the type-1 update writes the raw value. `theater_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Theater_pkey = dim_theater.theater_id` and `transaction.Create_dm` is in [`effective_datetime`, `expiration_datetime`); unmatched rows use the Unknown theater row (`theater_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | zip_code | varchar(10) | ZIP code | 90028 | Backend | [#L187](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L187) | [lookup] `ft.theater_key = dim_theater.theater_key` (L352-353). Latest type-1 value, not point-in-time. |

</details>

## 051. `country_code`

```mermaid
flowchart TB
  n0["`raw_import_cache.theater`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_theater` joins `public.fact_transaction`. The type-1 update writes the latest non-null country from the theater's `raw_import_cache.theater` history to every theater version, so the value is not point-in-time. Value column: `public.dim_theater.country_code`. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for country_code</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.theater` | 1 row / Theater_pkey per update | Country_cd | varchar(6) | Country code | US | Backend | [#L15](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/theater.sql#L15); [#L20-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/theater.sql#L20-L22) | [passthrough] MSSQL `tblTheater.Country_cd`, hourly create/update window. |
| `public.fact_transaction` | 1 row / transaction_guid | country_code | varchar(3) | Country code | US | Backend | [#L352-L353](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L352-L353) | [lookup] `public.dim_theater.country_code` joined on `theater_key`. Type-1: the latest non-null value in the theater's `raw_import_cache.theater` history is written to every version, so it is not point-in-time. `theater_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Theater_pkey = dim_theater.theater_id` and `transaction.Create_dm` is in [`effective_datetime`, `expiration_datetime`); unmatched rows use the Unknown theater row (`theater_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | country_code | varchar(3) | Country code | US | Backend | [#L188](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L188) | [lookup] `ft.theater_key = dim_theater.theater_key` (L352-353). Latest type-1 value, not point-in-time. |

</details>

## 052. `tht_alternate_theater_phone_name`

```mermaid
flowchart TB
  n0["`raw_import_cache.theater`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_theater` joined to `public.fact_transaction`. Value column: `public.dim_theater.alternate_theater_phone_name`. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for tht_alternate_theater_phone_name</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.theater` | 1 row / Theater_pkey per update | AltTheaterPhone_nm | varchar(100) | Alternate theater phone name | Carmike Wynnsong 12 | Backend | [#L19](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/theater.sql#L19); [#L20-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/theater.sql#L20-L22) | [passthrough] MSSQL `tblTheater.AltTheaterPhone_nm`, hourly create/update window; copy delete-window + insert. |
| `public.fact_transaction` | 1 row / transaction_guid | alternate_theater_phone_name | varchar(200) | Alternate theater phone name | Carmike Wynnsong 12 | Backend | [#L352-L353](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L352-L353) | [lookup] `public.dim_theater.alternate_theater_phone_name` joined on `theater_key`. Type-2 tracked: a change creates a new dimension version, so the value is as of the version valid at transaction create time. `theater_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Theater_pkey = dim_theater.theater_id` and `transaction.Create_dm` is in [`effective_datetime`, `expiration_datetime`); unmatched rows use the Unknown theater row (`theater_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | tht_alternate_theater_phone_name | varchar(200) | Alternate theater phone name | Carmike Wynnsong 12 | Backend | [#L189](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L189) | [lookup] `ft.theater_key = dim_theater.theater_key` (L352-353); value as of the theater version valid at transaction create time. |

</details>

## 053. `chain_specific_site_id`

```mermaid
flowchart TB
  n0["`raw_import_cache.theater`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_theater` joined to `public.fact_transaction`. Value column: `public.dim_theater.chain_specific_site_id`. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for chain_specific_site_id</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.theater` | 1 row / Theater_pkey per update | ChainSpecificSite_id | varchar(160) | Chain site id | 474 | Backend | [#L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/theater.sql#L21); [#L20-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/theater.sql#L20-L22) | [passthrough] MSSQL `tblTheater.ChainSpecificSite_id`, hourly create/update window; copy delete-window + insert. |
| `public.fact_transaction` | 1 row / transaction_guid | chain_specific_site_id | varchar(160) | Chain site id | 474 | Backend | [#L352-L353](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L352-L353) | [lookup] `public.dim_theater.chain_specific_site_id` joined on `theater_key`. Type-2 tracked: a change creates a new dimension version, so the value is as of the version valid at transaction create time. `theater_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Theater_pkey = dim_theater.theater_id` and `transaction.Create_dm` is in [`effective_datetime`, `expiration_datetime`); unmatched rows use the Unknown theater row (`theater_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | chain_specific_site_id | varchar(160) | Chain site id | 474 | Backend | [#L190](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L190) | [lookup] `ft.theater_key = dim_theater.theater_key` (L352-353); value as of the theater version valid at transaction create time. |

</details>

## 054. `paymentech_terminal_id`

```mermaid
flowchart TB
  n0["`raw_import_cache.theater`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_theater` joined to `public.fact_transaction`. Value column: `public.dim_theater.paymentech_terminal_id`. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for paymentech_terminal_id</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.theater` | 1 row / Theater_pkey per update | PaymentechTerminal_id | varchar(24) | Paymentech terminal id | 074114 | Backend | [#L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/theater.sql#L22); [#L20-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/theater.sql#L20-L22) | [passthrough] MSSQL `tblTheater.PaymentechTerminal_id`, hourly create/update window; copy delete-window + insert. |
| `public.fact_transaction` | 1 row / transaction_guid | paymentech_terminal_id | varchar(24) | Paymentech terminal id | 074114 | Backend | [#L352-L353](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L352-L353) | [lookup] `public.dim_theater.paymentech_terminal_id` joined on `theater_key`. Type-2 tracked: a change creates a new dimension version, so the value is as of the version valid at transaction create time. `theater_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Theater_pkey = dim_theater.theater_id` and `transaction.Create_dm` is in [`effective_datetime`, `expiration_datetime`); unmatched rows use the Unknown theater row (`theater_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | paymentech_terminal_id | varchar(24) | Paymentech terminal id | 074114 | Backend | [#L191](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L191) | [lookup] `ft.theater_key = dim_theater.theater_key` (L352-353); value as of the theater version valid at transaction create time. |

</details>

## 055. `cybersource_terminal_id`

```mermaid
flowchart TB
  n0["`raw_import_cache.theater`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_theater` is joined to `public.fact_transaction`. The current theater extract hardcodes `'(deprecated)'`; older Type-2 theater versions can still contain the former terminal ID. Value column: `public.dim_theater.cybersource_terminal_id`. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for cybersource_terminal_id</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.theater` | 1 row / Theater_pkey per update | CybersourceTerminal_id | varchar(24) | Cybersource terminal id (deprecated; extract hard-codes '(deprecated)') | (deprecated) | Backend | [#L23](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/theater.sql#L23); [#L20-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/theater.sql#L20-L22) | [passthrough] Extract hard-codes `'(deprecated)' as CybersourceTerminal_id` (L23); the MSSQL column is **not** read. |
| `public.fact_transaction` | 1 row / transaction_guid | cybersource_terminal_id | varchar(24) | Cybersource terminal id | (deprecated) | Backend | [#L352-L353](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L352-L353) | [lookup] `public.dim_theater.cybersource_terminal_id` joined on `theater_key`. Type-2 tracked: a change creates a new dimension version, so the value is as of the version valid at transaction create time. The extract now hard-codes `'(deprecated)'`, so only versions created before that change hold real IDs. `theater_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Theater_pkey = dim_theater.theater_id` and `transaction.Create_dm` is in [`effective_datetime`, `expiration_datetime`); unmatched rows use the Unknown theater row (`theater_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | cybersource_terminal_id | varchar(24) | Cybersource terminal id (deprecated; extract hard-codes '(deprecated)') | (deprecated) | Backend | [#L192](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L192) | [lookup] `ft.theater_key = dim_theater.theater_key` (L352-353); value as of the theater version valid at transaction create time. |

</details>

## 056. `screen_count`

```mermaid
flowchart TB
  n0["`raw_import_cache.theater`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_theater` joined to `public.fact_transaction`. Value column: `public.dim_theater.screen_count`. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for screen_count</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.theater` | 1 row / Theater_pkey per update | Screens_nb | smallint | Screen count | 12 | Backend | [#L48](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/theater.sql#L48); [#L20-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/theater.sql#L20-L22) | [passthrough] MSSQL `tblTheater.Screens_nb`, hourly create/update window; copy delete-window + insert. |
| `public.fact_transaction` | 1 row / transaction_guid | screen_count | smallint | Screen count | 12 | Backend | [#L352-L353](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L352-L353) | [lookup] `public.dim_theater.screen_count` joined on `theater_key`. Type-2 tracked: a change creates a new dimension version, so the value is as of the version valid at transaction create time. `theater_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Theater_pkey = dim_theater.theater_id` and `transaction.Create_dm` is in [`effective_datetime`, `expiration_datetime`); unmatched rows use the Unknown theater row (`theater_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | screen_count | smallint | Screen count | 12 | Backend | [#L193](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L193) | [lookup] `ft.theater_key = dim_theater.theater_key` (L352-353); value as of the theater version valid at transaction create time. |

</details>

## 057. `seat_count`

```mermaid
flowchart TB
  n0["`raw_import_cache.theater`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_theater` joined to `public.fact_transaction`. Value column: `public.dim_theater.seat_count`. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for seat_count</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.theater` | 1 row / Theater_pkey per update | Seats_nb | integer | Seat count | 1800 | Backend | [#L49](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/theater.sql#L49); [#L20-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/theater.sql#L20-L22) | [passthrough] MSSQL `tblTheater.Seats_nb`, hourly create/update window; copy delete-window + insert. |
| `public.fact_transaction` | 1 row / transaction_guid | seat_count | integer | Seat count | 1800 | Backend | [#L352-L353](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L352-L353) | [lookup] `public.dim_theater.seat_count` joined on `theater_key`. Type-2 tracked: a change creates a new dimension version, so the value is as of the version valid at transaction create time. `theater_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Theater_pkey = dim_theater.theater_id` and `transaction.Create_dm` is in [`effective_datetime`, `expiration_datetime`); unmatched rows use the Unknown theater row (`theater_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | seat_count | int | Seat count | 1800 | Backend | [#L194](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L194) | [lookup] `ft.theater_key = dim_theater.theater_key` (L352-353); value as of the theater version valid at transaction create time. |

</details>

## 058. `theater_time_zone_name`

```mermaid
flowchart TB
  n0["`raw_import_cache.theater`"]
  n1["`raw_import_cache.postalCodeTimeZone`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
```

**Notes:** `public.dim_theater` joins `public.fact_transaction`. `postalCodeTimeZone` supplies the time-zone name from the theater ZIP. When an incoming theater row has no ZIP, the new dimension version keeps the prior version's time zone (it is not re-resolved from the prior ZIP). The type-1 update then overwrites every version with the time zone of the latest non-null ZIP; if that ZIP has no `postalCodeTimeZone` match, the value becomes NULL. This stays documented as a dimension side flow. Value column: `public.dim_theater.theater_time_zone_name`. Value source: `raw_import_cache.postalCodeTimeZone.time_zone_name`; the theater ZIP selects the lookup value. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for theater_time_zone_name</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.theater` | 1 row / Theater_pkey per update | Zip_cd | varchar(20) | Theater ZIP (time-zone lookup key) | 90028 | Backend | [#L14](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/theater.sql#L14); [#L20-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/theater.sql#L20-L22) | [passthrough] MSSQL `tblTheater.Zip_cd`. |
| `raw_import_cache.postalCodeTimeZone` | 1 row / postal_code | time_zone_name | varchar(50) | IANA time zone for ZIP | America/Los_Angeles | Third-party |  | [passthrough] No extract or copy SQL in the repo. |
| `public.fact_transaction` | 1 row / transaction_guid | theater_time_zone_name | varchar(50) | Theater time zone | America/Los_Angeles | Third-party | [#L352-L353](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L352-L353) | [lookup] `public.dim_theater.theater_time_zone_name` joined on `theater_key`. Type-1: `postalCodeTimeZone.time_zone_name` for `TRIM(UPPER(latest ZIP))`, written to every version; an unmatched ZIP sets NULL. `theater_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Theater_pkey = dim_theater.theater_id` and `transaction.Create_dm` is in [`effective_datetime`, `expiration_datetime`); unmatched rows use the Unknown theater row (`theater_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | theater_time_zone_name | varchar(50) | Theater timezone | America/Los_Angeles | Third-party | [#L195](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L195) | [lookup] `ft.theater_key = dim_theater.theater_key` (L352-353). |

</details>

## 059. `dma_market_name`

```mermaid
flowchart TB
  n0["`raw_import_cache.designatedMarketArea`"]
  n1["`raw_import_cache.theater`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n3
  n1 --> n2
  n2 --> n3
```

**Notes:** The field value comes from `raw_import_cache.designatedMarketArea.market_name`. Analytics joins the DMA source with the transaction’s theater context from `public.fact_transaction`; the theater dimension supports that match. The ZIP is only used to find the market row, not as the field value. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for dma_market_name</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.theater` | 1 row / Theater_pkey per update | Zip_cd | varchar(20) | Theater ZIP (DMA lookup key) | 90028 | Backend | [#L14](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/theater.sql#L14); [#L20-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/theater.sql#L20-L22) | [passthrough] MSSQL `tblTheater.Zip_cd`, hourly create/update window. |
| `raw_import_cache.designatedMarketArea` | ~1 row / zip_code (4 duplicate ZIPs in prd) | market_name | varchar(255) | DMA market name | Los Angeles | Third-party |  | [passthrough] No extract or copy SQL in the repo. `zip_code` is varchar(6). |
| `public.fact_transaction` | 1 row / transaction_guid | zip_code | varchar(10) | Theater ZIP used to find the DMA row | 90028 | Backend | [#L352-L353](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L352-L353) | [lookup] `public.dim_theater.zip_code` joined on `theater_key`. Type-1 latest ZIP; Analytics matches it exactly to `designatedMarketArea.zip_code`. `theater_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Theater_pkey = dim_theater.theater_id` and `transaction.Create_dm` is in [`effective_datetime`, `expiration_datetime`); unmatched rows use the Unknown theater row (`theater_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | dma_market_name | varchar(255) | DMA market name | Los Angeles | Third-party | [#L196](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L196) | [lookup] `LEFT JOIN raw_import_cache.designatedMarketArea dma ON dma.zip_code = tht.zip_code` (exact match; NULL when unmatched); selects `dma.market_name` (L196). |

</details>

## 060. `transaction_type_id`

```mermaid
flowchart TB
  n0["`raw_import_cache.transaction`"]
  n1["`raw_import_cache.transactionPayment`"]
  n2["`raw_import_cache.transactionItem`"]
  n3["`public.fact_transaction`"]
  n4["`analytics.transactions_data_source`"]
  n0 --> n3
  n1 --> n3
  n2 --> n3
  n3 --> n4
```

**Notes:** `public.dim_transaction_type` joined to `public.fact_transaction`. Value column: `public.dim_transaction_type.transaction_type_id`. Transactions whose `Transaction_tp` is `Subscription Purchase` (Alexa/fan-club) are excluded when `warehouse_loader.fact_transaction_base` is loaded (DE-11294), so they never reach `public.fact_transaction` or the analytics table, although the value can still exist in `public.dim_transaction_type`.

<details>
<summary>Lineage table for transaction_type_id</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transaction` | 1 row / transaction_guid | Transaction_tp | varchar(40) | Transaction type (per-transaction source) | POSS-Vista Ticket Purchase | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L3); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] MSSQL `tblTransaction.Transaction_tp`, half-hourly create_dm window. |
| `raw_import_cache.transactionPayment` | 1 row / transaction_guid + payment_guid | transaction_tp | varchar(40) | Transaction type (dim seed only) | POSS-Vista Ticket Purchase | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionPayment.sql#L3); [#L33-L51](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionPayment.sql#L33-L51) | [passthrough] Seeds dim only (dimTransactionType L2-12). |
| `raw_import_cache.transactionItem` | 1 row / transaction_guid + item_guid | transaction_tp | varchar(160) | Transaction type (dim seed only) | POSS-Vista Ticket Purchase | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L3); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L16-L18) | [passthrough] Seeds dim only (dimTransactionType L14-24). |
| `public.fact_transaction` | 1 row / transaction_guid | transaction_type_id | varchar(40) | Transaction type | POSS-Vista Ticket Purchase | Backend | [#L356-L357](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L356-L357) | [lookup] `public.dim_transaction_type.transaction_type_id` joined on `transaction_type_key`. New values are inserted as `MIN(TRIM(transaction_tp))` per `LOWER(TRIM())`, seeded from transactionPayment, transactionItem, then transaction. `transaction_type_key` is set in `warehouse_loader.fact_transaction_base` where `dim_transaction_type.transaction_type_id = raw_import_cache.transaction.Transaction_tp` (exact match); unmatched rows use the `transaction_type_id = ''` (Unknown) row. `Subscription Purchase` rows are excluded from the base load (DE-11294). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | transaction_type_id | varchar(40) | Transaction type | POSS-Vista Ticket Purchase | Backend | [#L197](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L197) | [lookup] `ft.transaction_type_key = dim_transaction_type.transaction_type_key` (L356-357). |

</details>

## 061. `transaction_type_name`

```mermaid
flowchart TB
  n0["`raw_import_cache.transaction`"]
  n1["`raw_import_cache.transactionPayment`"]
  n2["`raw_import_cache.transactionItem`"]
  n3["`public.fact_transaction`"]
  n4["`analytics.transactions_data_source`"]
  n0 --> n3
  n1 --> n3
  n2 --> n3
  n3 --> n4
```

**Notes:** `public.dim_transaction_type` joined to `public.fact_transaction`. Value column: `public.dim_transaction_type.transaction_type_name`. Transactions whose `Transaction_tp` is `Subscription Purchase` (Alexa/fan-club) are excluded when `warehouse_loader.fact_transaction_base` is loaded (DE-11294), so they never reach `public.fact_transaction` or the analytics table, although the value can still exist in `public.dim_transaction_type`.

<details>
<summary>Lineage table for transaction_type_name</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transaction` | 1 row / transaction_guid | Transaction_tp | varchar(40) | Transaction type (per-transaction source) | POSS-Vista Ticket Purchase | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L3); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] MSSQL `tblTransaction.Transaction_tp`, half-hourly create_dm window. |
| `raw_import_cache.transactionPayment` | 1 row / transaction_guid + payment_guid | transaction_tp | varchar(40) | Transaction type (dim seed only) | POSS-Vista Ticket Purchase | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionPayment.sql#L3); [#L33-L51](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionPayment.sql#L33-L51) | [passthrough] Seeds dim only (dimTransactionType L2-12). |
| `raw_import_cache.transactionItem` | 1 row / transaction_guid + item_guid | transaction_tp | varchar(160) | Transaction type (dim seed only) | POSS-Vista Ticket Purchase | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L3); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L16-L18) | [passthrough] Seeds dim only (dimTransactionType L14-24). |
| `public.fact_transaction` | 1 row / transaction_guid | transaction_type_name | varchar(40) | Transaction type name (same as the id) | POSS-Vista Ticket Purchase | Backend | [#L356-L357](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L356-L357) | [lookup] `public.dim_transaction_type.transaction_type_name` joined on `transaction_type_key`. Inserted with the same `MIN(TRIM(transaction_tp))` value as the id. `transaction_type_key` is set in `warehouse_loader.fact_transaction_base` where `dim_transaction_type.transaction_type_id = raw_import_cache.transaction.Transaction_tp` (exact match); unmatched rows use the `transaction_type_id = ''` (Unknown) row. `Subscription Purchase` rows are excluded from the base load (DE-11294). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | transaction_type_name | varchar(40) | Transaction type | POSS-Vista Ticket Purchase | Backend | [#L198](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L198) | [lookup] `ft.transaction_type_key = dim_transaction_type.transaction_type_key` (L356-357). |

</details>

## 062. `user_agent_id`

```mermaid
flowchart TB
  n0["`raw_import_cache.transaction`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_user_agent` joined to `public.fact_transaction`. Value column: `public.dim_user_agent.user_agent_id`.

<details>
<summary>Lineage table for user_agent_id</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transaction` | 1 row / transaction_guid | UserAgent_nm | varchar(480) | Raw browser/app user agent | Mozilla/5.0 (iPhone; CPU iPhone OS 17_0 like Mac OS X) ... | Backend | [#L12](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L12); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] MSSQL `tblTransaction.UserAgent_nm`, half-hourly create_dm window. |
| `public.fact_transaction` | 1 row / transaction_guid | user_agent_id | varchar(480) | User agent string | Mozilla/5.0 (iPhone; CPU iPhone OS 17_0 like Mac OS X) ... | Backend | [#L358-L359](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L358-L359) | [lookup] `public.dim_user_agent.user_agent_id` joined on `user_agent_key`. New values are inserted as `MIN(TRIM(UserAgent_nm))` per `LOWER(TRIM())`. `user_agent_key` is set in `warehouse_loader.fact_transaction_base` where `dim_user_agent.user_agent_id = raw_import_cache.transaction.UserAgent_nm` (exact match); unmatched rows use the `user_agent_id = ''` (Unknown) row. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | user_agent_id | varchar(480) | User agent string | Mozilla/5.0 (iPhone; CPU iPhone OS 17_0 like Mac OS X) ... | Backend | [#L199](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L199) | [lookup] `ft.user_agent_key = dim_user_agent.user_agent_key` (L358-359). |

</details>

## 063. `user_agent_description`

```mermaid
flowchart TB
  n0["`raw_import_cache.transaction`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_user_agent` joined to `public.fact_transaction`. Value column: `public.dim_user_agent.user_agent_description`.

<details>
<summary>Lineage table for user_agent_description</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transaction` | 1 row / transaction_guid | UserAgent_nm | varchar(480) | Raw browser/app user agent | Mozilla/5.0 (iPhone; CPU iPhone OS 17_0 like Mac OS X) ... | Backend | [#L12](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L12); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] MSSQL `tblTransaction.UserAgent_nm`, half-hourly create_dm window. |
| `public.fact_transaction` | 1 row / transaction_guid | user_agent_description | varchar(480) | User agent string (same as the id) | Mozilla/5.0 (iPhone; CPU iPhone OS 17_0 like Mac OS X) ... | Backend | [#L358-L359](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L358-L359) | [lookup] `public.dim_user_agent.user_agent_description` joined on `user_agent_key`. Inserted with the same `MIN(TRIM(UserAgent_nm))` value as the id. `user_agent_key` is set in `warehouse_loader.fact_transaction_base` where `dim_user_agent.user_agent_id = raw_import_cache.transaction.UserAgent_nm` (exact match); unmatched rows use the `user_agent_id = ''` (Unknown) row. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | user_agent_description | varchar(480) | User agent string | Mozilla/5.0 (iPhone; CPU iPhone OS 17_0 like Mac OS X) ... | Backend | [#L200](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L200) | [lookup] `ft.user_agent_key = dim_user_agent.user_agent_key` (L358-359). |

</details>

## 064. `purchase_funnel_id`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionPurchaseFunnel`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_purchase_funnel` joined to `public.fact_transaction`. Value column: `public.dim_purchase_funnel.purchase_funnel_id`.

<details>
<summary>Lineage table for purchase_funnel_id</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionPurchaseFunnel` | 1 row / transaction_guid + Funnel_cd | Funnel_cd | varchar(160) | Purchase funnel code | iosHandheld_MobileExpress | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionPurchaseFunnel.sql#L3); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionPurchaseFunnel.sql#L18-L20) | [passthrough] MSSQL `tblTransaction INNER JOIN tblTransaction_PurchaseFunnel`, hourly by transaction Create_dm; copy delete-window + insert. |
| `public.fact_transaction` | 1 row / transaction_guid | purchase_funnel_id | varchar(40) | Funnel id | iosHandheld_MobileExpress | Backend | [#L360-L361](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L360-L361) | [lookup] `public.dim_purchase_funnel.purchase_funnel_id` joined on `purchase_funnel_key`. New codes are inserted as `MIN(TRIM(Funnel_cd))` per `LOWER(TRIM())`. `purchase_funnel_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPurchaseFunnel.Funnel_cd = dim_purchase_funnel.purchase_funnel_id` (exact match; funnel rows joined when `Transaction_create_dm` is in the batch window); unmatched rows use the `purchase_funnel_id = ''` (Unknown) row. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | purchase_funnel_id | varchar(40) | Funnel id | iosHandheld_MobileExpress | Backend | [#L201](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L201) | [lookup] `ft.purchase_funnel_key = dim_purchase_funnel.purchase_funnel_key` (L360-361). |

</details>

## 065. `purchase_funnel_name`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionPurchaseFunnel`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_purchase_funnel` joined to `public.fact_transaction`. Value column: `public.dim_purchase_funnel.purchase_funnel_name`.

<details>
<summary>Lineage table for purchase_funnel_name</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionPurchaseFunnel` | 1 row / transaction_guid + Funnel_cd | Funnel_cd | varchar(160) | Purchase funnel code (MSSQL tblTransaction_PurchaseFunnel.Funnel_cd) | iosHandheld_MobileExpress | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionPurchaseFunnel.sql#L3); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionPurchaseFunnel.sql#L18-L20) | [passthrough] Inner join of tblTransaction and tblTransaction_PurchaseFunnel on Transaction_GUID, window on t.Create_dm; loaded by delete/insert on Transaction_create_dm. |
| `public.fact_transaction` | 1 row / transaction_guid | purchase_funnel_name | varchar(100) | Funnel name (same as the code) | iosHandheld_MobileExpress | Backend | [#L360-L361](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L360-L361) | [lookup] `public.dim_purchase_funnel.purchase_funnel_name` joined on `purchase_funnel_key`. Inserted with the same `MIN(TRIM(Funnel_cd))` value as the id; the pre-seeded `''` row is named Unknown. `purchase_funnel_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPurchaseFunnel.Funnel_cd = dim_purchase_funnel.purchase_funnel_id` (exact match; funnel rows joined when `Transaction_create_dm` is in the batch window); unmatched rows use the `purchase_funnel_id = ''` (Unknown) row. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | purchase_funnel_name | varchar(100) | Funnel name | iosHandheld_MobileExpress | Backend | [#L202](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L202) | [lookup] LEFT JOIN dim_purchase_funnel on purchase_funnel_key. |

</details>

## 066. `return_method`

```mermaid
flowchart TB
  n0["`raw_import_cache.returnType`"]
  n1["`raw_import_cache.transactionCommitted`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
```

**Notes:** `public.dim_return_type` joined to `public.fact_transaction`. Value column: `public.dim_return_type.return_method`.

<details>
<summary>Lineage table for return_method</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.returnType` | 1 row / returnTypeCode | returnMethod | varchar(20) | Return-type reference feed | REF / Refund / Self-service | Backend |  | [passthrough] No extract or copy SQL in the repo. |
| `raw_import_cache.transactionCommitted` | 1 row / transaction_guid | Confirmation_cd | varchar(40) | POS confirmation code; the first 3 characters mark the return type | REF123456 | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L3); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L19-L21) | [passthrough] tblTransactionCommitted.Confirmation_cd. |
| `public.fact_transaction` | 1 row / transaction_guid | return_method | varchar(20) | Return method | Self-service | Backend | [#L362-L363](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L362-L363) | [lookup] `public.dim_return_type.return_method` joined on `return_type_key`. From `raw_import_cache.returnType.returnMethod` (UPDATE existing codes, INSERT new ones). `return_type_key` is set in `warehouse_loader.fact_transaction_base` where `LEFT(raw_import_cache.transactionCommitted.Confirmation_cd, 3)` is EXH, REF or RET and equals `dim_return_type.return_type_code`; otherwise the `return_type_code = ''` (Non-return) row. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | return_method | varchar(20) | Return method | Self-service | Backend | [#L203](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L203) | [lookup] dim_return_type.return_method via return_type_key. Values: Non-return, Self-service, Customer Service. |

</details>

## 067. `return_type_code`

```mermaid
flowchart TB
  n0["`raw_import_cache.returnType`"]
  n1["`raw_import_cache.transactionCommitted`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
```

**Notes:** `public.dim_return_type` joined to `public.fact_transaction`. Value column: `public.dim_return_type.return_type_code`.

<details>
<summary>Lineage table for return_type_code</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.returnType` | 1 row / returnTypeCode | returnTypeCode | varchar(3) | Return-type reference feed | REF / Refund / Self-service | Backend |  | [passthrough] No extract or copy SQL in the repo. |
| `raw_import_cache.transactionCommitted` | 1 row / transaction_guid | Confirmation_cd | varchar(40) | POS confirmation code; the first 3 characters mark the return type | REF123456 | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L3); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L19-L21) | [passthrough] tblTransactionCommitted.Confirmation_cd. |
| `public.fact_transaction` | 1 row / transaction_guid | return_type_code | varchar(3) | Return type code | REF | Backend | [#L362-L363](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L362-L363) | [lookup] `public.dim_return_type.return_type_code` joined on `return_type_key`. From `raw_import_cache.returnType.returnTypeCode`. `return_type_key` is set in `warehouse_loader.fact_transaction_base` where `LEFT(raw_import_cache.transactionCommitted.Confirmation_cd, 3)` is EXH, REF or RET and equals `dim_return_type.return_type_code`; otherwise the `return_type_code = ''` (Non-return) row. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | return_type_code | varchar(3) | Return type code | REF | Backend | [#L204](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L204) | [lookup] dim_return_type.return_type_code. Values '', EXH, REF, RET. |

</details>

## 068. `return_type_description`

```mermaid
flowchart TB
  n0["`raw_import_cache.returnType`"]
  n1["`raw_import_cache.transactionCommitted`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
```

**Notes:** `public.dim_return_type` joined to `public.fact_transaction`. Value column: `public.dim_return_type.return_type_description`.

<details>
<summary>Lineage table for return_type_description</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.returnType` | 1 row / returnTypeCode | returnTypeDescription | varchar(20) | Return-type reference feed | REF / Refund / Self-service | Backend |  | [passthrough] No extract or copy SQL in the repo. |
| `raw_import_cache.transactionCommitted` | 1 row / transaction_guid | Confirmation_cd | varchar(40) | POS confirmation code; the first 3 characters mark the return type | REF123456 | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L3); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L19-L21) | [passthrough] tblTransactionCommitted.Confirmation_cd. |
| `public.fact_transaction` | 1 row / transaction_guid | return_type_description | varchar(20) | Return type description | Refund | Backend | [#L362-L363](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L362-L363) | [lookup] `public.dim_return_type.return_type_description` joined on `return_type_key`. From `raw_import_cache.returnType.returnTypeDescription`. `return_type_key` is set in `warehouse_loader.fact_transaction_base` where `LEFT(raw_import_cache.transactionCommitted.Confirmation_cd, 3)` is EXH, REF or RET and equals `dim_return_type.return_type_code`; otherwise the `return_type_code = ''` (Non-return) row. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | return_type_description | varchar(20) | Return type description | Refund | Backend | [#L205](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L205) | [lookup] dim_return_type.return_type_description. Values Non-return, Exchange, Refund, Return. |

</details>

## 069. `Affiliate Grouping`

```mermaid
flowchart TB
  n0["`raw_import_cache.affiliate`"]
  n1["`raw_import_cache.transaction`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
```

**Notes:** `public.dim_affiliate` joins `public.fact_transaction`. Primary: `raw_import_cache.affiliate`; `raw_import_cache.transaction` seeds IDs missing from affiliate. Value is derived with CASE from `public.dim_affiliate.affiliate_id`.

<details>
<summary>Lineage table for Affiliate Grouping</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.affiliate` | 1 row / affiliate_id | Affiliate_id | integer | Affiliate master (MSSQL tblAffiliate) | 11879 | Backend | [#L1](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_affiliate.sql#L1); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_affiliate.sql#L4-L6) | [passthrough] Full reload (DELETE then COPY). |
| `raw_import_cache.transaction` | 1 row / transaction_guid | Affiliate_id | integer | Affiliate on the transaction (tblTransaction) | 11879 | Backend | [#L9](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L9); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] Window on create_dm. |
| `public.fact_transaction` | 1 row / transaction_guid | affiliate_id | int | Affiliate id evaluated by the CASE | 11879 | Backend | [#L344-L345](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L344-L345) | [lookup] `public.dim_affiliate.affiliate_id` joined on `affiliate_key`. `affiliate_key` is set in `warehouse_loader.fact_transaction_base` where `dim_affiliate.affiliate_id = raw_import_cache.transaction.Affiliate_id`; NULL or unmatched IDs use the `affiliate_id = 0` (Unknown) row. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | Affiliate Grouping | varchar(256) | Detailed affiliate bucket | iPhone App | Derived | [#L206-L232](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L206-L232) | [conditional] First-match CASE on `dim_affiliate.affiliate_id`: 'iPhone App' (11879, 11862, 12100, 12099, 12450, 12796); 'Android App' (12139, 12003, 12202, 12192, 12131, 12797); 'Fandango O&O: Core Fandango' (NULL, 0, -1, 12240, 12093, 11828, 12062, 12249, 12004, 11905, 12200, 12097, 12278, 12007, 12095, 11950, 11951, 13053); 'Fandango O&O: Flixster' (13044, 13045, 13038, 13039, 13040, 13041, 13070, 13071, 11747, 13069); 'Fandango O&O: Rotten Tomatoes' (13036, 13037); 'Portal: Google OneBox' (11584, 11586); 'Portal: IMDb' (12896, 12899, 12897, 12894, 12900, 12898, 12895, 10243, 12844, 12847, 12848, 12845, 12843, 12846, 12849); 'Portal: AOL' (12377, 12378, 12394, 12551, 12552, 12553, 12281); 'Portal: Yahoo' (12215, 12216); 'Portal: MSN' (12415, 12416); 'Portal: NCM' (11551, 12756, 11871, 12971); 'Portal: IMAX' (11533, 11949, 11944, 11498); 'Portal: Bing' (12988, 12987, 12323, 12315, 12316, 13031); 'White Label: AMC' (11607, 11688, 11907, 12383, 12384, 12498, 12632, 11655, 11656, 11657, 11658, 11659, 11660, 11661, 11662, 11663, 11664, 11763, 12010); 'White Label: Regal' (12878, 12879, 12963, 11481, 12284, 12964, 12283, 12232, 11874, 11919, 12233); 'White Label: Cobb' (12112, 11491); 'White Label: Marcus' (12982, 12560); 'Other White Labels' (11929, 11488, 12259, 11487, 11484, 12633, 12959, 12856, 12719, 11568, 11614, 11482, 11855, 11478, 11479, 11480, 11483, 11485, 11486, 11489, 11490, 11548, 11558, 11589, 11616, 11645, 12273, 12628, 12673, 12674, 12758, 13023, 13026); 'Facebook Ticketing' (13059); 'Facebook Messenger Bot' (13050); 'Apple iMessage' (13061); 'Apple Spotlight Search' (27753); 'Snapchat Ticketing' (13056); 'Amazon Alexa' (13063); ELSE 'Other Referrers'. |

</details>

## 070. `Affiliate Grouping - HIGH LEVEL BINS`

```mermaid
flowchart TB
  n0["`raw_import_cache.affiliate`"]
  n1["`raw_import_cache.transaction`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
```

**Notes:** `public.dim_affiliate` joins `public.fact_transaction`. Primary: `raw_import_cache.affiliate`; `raw_import_cache.transaction` seeds IDs missing from affiliate. Value is derived with CASE from `public.dim_affiliate.affiliate_id`.

<details>
<summary>Lineage table for Affiliate Grouping - HIGH LEVEL BINS</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.affiliate` | 1 row / affiliate_id | Affiliate_id | integer | Affiliate master (MSSQL tblAffiliate) | 11879 | Backend | [#L1](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_affiliate.sql#L1); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_affiliate.sql#L4-L6) | [passthrough] Full reload (DELETE then COPY). |
| `raw_import_cache.transaction` | 1 row / transaction_guid | Affiliate_id | integer | Affiliate on the transaction (tblTransaction) | 11879 | Backend | [#L9](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L9); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] Window on create_dm. |
| `public.fact_transaction` | 1 row / transaction_guid | affiliate_id | int | Affiliate id evaluated by the CASE | 11879 | Backend | [#L344-L345](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L344-L345) | [lookup] `public.dim_affiliate.affiliate_id` joined on `affiliate_key`. `affiliate_key` is set in `warehouse_loader.fact_transaction_base` where `dim_affiliate.affiliate_id = raw_import_cache.transaction.Affiliate_id`; NULL or unmatched IDs use the `affiliate_id = 0` (Unknown) row. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | Affiliate Grouping - HIGH LEVEL BINS | varchar(256) | High-level bucket | Fandango O&O | Derived | [#L233-L244](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L233-L244) | [conditional] 'Fandango O&O' for NULL or the 38-id list (0, -1, core, app, Flixster and RT ids); 'Portal: Google OneBox' (11584,11586); ELSE 'Other Non-O&O'. 11862, 12450 and 13053 are NOT in the O&O list, so they land in Other Non-O&O even though the detailed grouping puts them in O&O buckets. |

</details>

## 071. `apps`

```mermaid
flowchart TB
  n0["`raw_import_cache.affiliate`"]
  n1["`raw_import_cache.transaction`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
```

**Notes:** Analytics derives `apps` from `dim_affiliate.affiliate_id` using CASE rules. `public.dim_affiliate` joins `public.fact_transaction`; `raw_import_cache.affiliate` supplies affiliate details, and `raw_import_cache.transaction` seeds IDs not present in affiliate. Value is derived with CASE from `public.dim_affiliate.affiliate_id`.

<details>
<summary>Lineage table for apps</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.affiliate` | 1 row / affiliate_id | Affiliate_id | integer | Affiliate master (MSSQL tblAffiliate) | 11879 | Backend | [#L1](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_affiliate.sql#L1); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_affiliate.sql#L4-L6) | [passthrough] Full reload (DELETE then COPY). |
| `raw_import_cache.transaction` | 1 row / transaction_guid | Affiliate_id | integer | Affiliate on the transaction (tblTransaction) | 11879 | Backend | [#L9](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L9); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] Window on create_dm. |
| `public.fact_transaction` | 1 row / transaction_guid | affiliate_id | int | Affiliate id evaluated by the CASE | 11879 | Backend | [#L344-L345](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L344-L345) | [lookup] `public.dim_affiliate.affiliate_id` joined on `affiliate_key`. `affiliate_key` is set in `warehouse_loader.fact_transaction_base` where `dim_affiliate.affiliate_id = raw_import_cache.transaction.Affiliate_id`; NULL or unmatched IDs use the `affiliate_id = 0` (Unknown) row. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | apps | varchar(256) | App bucket | Fandango App: iPhone | Derived | [#L245-L258](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L245-L258) | [conditional] First-match CASE on `dim_affiliate.affiliate_id`: 'Fandango App: iPhone' (11879, 12796); 'Fandango App: iPad' (12093); 'Fandango App: Android Phone' (11951, 12003, 12797); 'Fandango App: Android Tablet' (12139, 12202, 12249); 'Flixster App: Android Phone' (13039, 13070); 'Flixster App: iPhone' (13041, 13069); 'Flixster App: iPad' (13044, 11747); 'Flixster App: Android Tablet' (13045, 13071); 'Other O&O Apps' (11905, 11950, 12004, 12007, 12062, 12200, 13053, 12966, 12967); ELSE 'Non-App'. The `PurchaseChannel_cd = 'WAP'` condition is commented out, so channel is not checked. |

</details>

## 072. `platform`

```mermaid
flowchart TB
  n0["`raw_import_cache.transaction`"]
  n1["`raw_import_cache.affiliate`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
```

**Notes:** Analytics derives `platform` from `dim_channel.channel_name` and `dim_affiliate.affiliate_id` using CASE rules. Both dimensions join to `public.fact_transaction`; `raw_import_cache.transaction` supplies channel IDs and seeds affiliate IDs not present in `raw_import_cache.affiliate`. Value is derived with CASE from `public.dim_channel.channel_name` and `public.dim_affiliate.affiliate_id`.

<details>
<summary>Lineage table for platform</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transaction` | 1 row / transaction_guid | Channel_cd; Affiliate_id | varchar(40); integer | Purchase channel and affiliate (tblTransaction) | WAP; 11879 | Backend | [warehouse_raw_import_cache_transaction.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] Window on create_dm. |
| `raw_import_cache.affiliate` | 1 row / affiliate_id | Affiliate_id | integer | Affiliate master | 11879 | Backend | [#L1](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_affiliate.sql#L1); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_affiliate.sql#L4-L6) | [passthrough] Full reload. |
| `public.fact_transaction` | 1 row / transaction_guid | channel_name; affiliate_id | varchar(40); int | Channel name and affiliate id evaluated by the CASE | WAP; 11879 | Backend | [#L348-L349](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L348-L349); [#L344-L345](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L344-L345) | [lookup] `public.dim_channel.channel_name` joined on `channel_key` and `public.dim_affiliate.affiliate_id` joined on `affiliate_key`. `channel_key` is set in `warehouse_loader.fact_transaction_base` where `LOWER(TRIM(dim_channel.channel_id)) = LOWER(TRIM(raw_import_cache.transaction.Channel_cd))`; unmatched codes use the `channel_id = ''` (Unknown) row. `affiliate_key` is set in `warehouse_loader.fact_transaction_base` where `dim_affiliate.affiliate_id = raw_import_cache.transaction.Affiliate_id`; NULL or unmatched IDs use the `affiliate_id = 0` (Unknown) row. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | platform | varchar(256) | Platform bucket | Mobile Apps | Derived | [#L259-L286](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L259-L286) | [conditional] First-match CASE (case-sensitive): `channel_name = 'Platform'` → 'Platform'; 13059 → 'Facebook Ticketing'; 13050 → 'Facebook Messenger Bot'; 13061 → 'Apple iMessage'; 13056 → 'Snapchat Ticketing'; 13063 → 'Amazon Alexa'; `channel_name = 'WAP'` and affiliate in the 24-id app list (12139, 12200, 12202, 11950, 12093, 11879, 12003, 12004, 12007, 11951, 12062, 12249, 11905, 12796, 12797, 13039, 13041, 13044, 13045, 13053, 13070, 13071, 11747, 13069) → 'Mobile Apps'; `channel_name = 'WAP'` and affiliate NOT IN the 22-id list (the app list without 13070, 13071, 11747, 13069, plus 12966, 12967) or NULL → 'Mobile Web'; `channel_name = 'Web'` → 'Web'; ELSE 'Other'. WAP + 12966/12967 therefore lands in 'Other'. |

</details>

## 073. `item_qty`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionItem`"]
  n1["`raw_import_cache.transaction`"]
  n2["`public.fact_transaction_item`"]
  n3["`warehouse_loader.fact_transaction_base`"]
  n4["`warehouse_loader.fact_transaction_item_aggregate`"]
  n5["`public.fact_transaction`"]
  n6["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n3
  n2 --> n4
  n3 --> n5
  n4 --> n5
  n5 --> n6
```

**Notes:** Temporary ETL tables excluded from the flow: `#transaction_item_aggregate`, which builds the item totals before the upsert into `warehouse_loader.fact_transaction_item_aggregate`. `warehouse_loader.fact_transaction_base` is shown because `public.dim_transaction_type`, joined on its `transaction_type_key`, decides whether the item aggregate is joined (refund rows get NULL).

<details>
<summary>Lineage table for item_qty</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionItem` | 1 row / transaction_guid + item_guid | Item_qy; POS_TicketType_nm; Item_tp | integer; varchar; varchar(160) | Quantity, ticket type, item type (tblTransaction_Item) | 2; Adult; Ticket | Backend | [warehouse_raw_import_cache_transactionItem.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionItem.sql); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L16-L18) | [passthrough] Joined to tblTransaction, window on create_dm. |
| `raw_import_cache.transaction` | 1 row / transaction_guid | Transaction_tp | varchar(40) | Transaction type | POSS-Vista Ticket Purchase | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L3); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] MSSQL `tblTransaction.Transaction_tp`; selects the transaction type key in the base load. |
| `public.fact_transaction_item` | 1 row / transaction_guid + item_guid | item_count; ticket_type_description; source_item_type | integer; varchar; varchar(160) | Item quantity and type | 2 | Backend | [factTransactionItem.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionItem.sql) | [passthrough] Item_qy → item_count; POS_TicketType_nm → ticket_type_description; Item_tp → source_item_type. Inner join to fact_transaction_base. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_type_id | varchar(40) | Transaction type used to gate the item aggregate | POSS-Vista Ticket Purchase | Backend | [#L160-L161](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L160-L161) | [lookup/conditional] `public.dim_transaction_type.transaction_type_id` joined on the base row's `transaction_type_key` in `factTransaction.sql`; `warehouse_loader.fact_transaction_item_aggregate` is joined only when it is not `'Refund'`, so refund rows get NULL. The base table also supplies the rows loaded into `public.fact_transaction`. |
| `warehouse_loader.fact_transaction_item_aggregate` | 1 row / transaction_guid | item_count | integer | Non-donation, non-subscription item count | 2 | Derived | [#L28-L31](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/factTransactionItemAggregate.sql#L28-L31) | [aggregate] SUM(CASE WHEN ticket_type_description ILIKE '%subscription%' THEN 0 ELSE item_count END) over source_item_type <> 'Donation' lines; upsert. |
| `public.fact_transaction` | 1 row / transaction_guid | item_count | integer | Item count | 2 | Derived | [#L105](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L105) | [lookup] ftia.item_count; the aggregate is joined only when transaction_type_id != 'Refund', so NULL on refunds. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | item_qty | integer | Item qty | 2 | Derived | [#L287](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L287) | [passthrough] ft.item_count AS item_qty. |

</details>

## 074. `gross_transaction_amount`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionPayment`"]
  n1["`raw_import_cache.transactionItem`"]
  n2["`raw_import_cache.transaction`"]
  n3["`public.fact_payment`"]
  n4["`public.fact_transaction_item`"]
  n5["`warehouse_loader.fact_transaction_base`"]
  n6["`warehouse_loader.fact_payment_aggregate`"]
  n7["`warehouse_loader.fact_transaction_item_aggregate`"]
  n8["`public.fact_transaction`"]
  n9["`analytics.transactions_data_source`"]
  n0 --> n3
  n1 --> n4
  n2 --> n5
  n3 --> n6
  n4 --> n7
  n5 --> n8
  n6 --> n8
  n7 --> n8
  n8 --> n9
```

**Notes:** The payment aggregate uses `public.dim_payment_instrument` and `public.dim_payment_type` as side checks; these dimensions are not shown in the permanent flow. Temporary ETL tables excluded from the flow: `#fact_payment_aggregate` and `#transaction_item_aggregate`, built before the upserts into the two `warehouse_loader` aggregates. `warehouse_loader.fact_transaction_base` is shown because `public.dim_transaction_type`, joined on its `transaction_type_key`, decides whether the item aggregate is joined (refund rows get NULL).

<details>
<summary>Lineage table for gross_transaction_amount</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionPayment` | 1 row / transaction_guid + payment_guid | Transaction_at | numeric(10,4) | Payment amount (tblTransaction_Payment) | 42.50 | Backend | [#L26](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionPayment.sql#L26); [#L33-L51](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionPayment.sql#L33-L51) | [passthrough] Window on create_dm. |
| `raw_import_cache.transactionItem` | 1 row / transaction_guid + item_guid | Item_at; Item_tp; transaction_tp | numeric(10,4); varchar(160); varchar(160) | Item amount and types | 1.00; Donation; Refund | Backend | [warehouse_raw_import_cache_transactionItem.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionItem.sql); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L16-L18) | [passthrough] From MSSQL `tblTransaction_Item` joined to `tblTransaction`; half-hourly window on the transaction `create_dm`. |
| `raw_import_cache.transaction` | 1 row / transaction_guid | Transaction_tp | varchar(40) | Transaction type | POSS-Vista Ticket Purchase | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L3); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] MSSQL `tblTransaction.Transaction_tp`; selects the transaction type key in the base load. |
| `public.fact_payment` | 1 row / transaction_guid + payment_guid | transaction_amount | numeric(19,4) | Payment amount | 42.50 | Backend | [#L266](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factPayment.sql#L266) | [passthrough] tp.Transaction_at. |
| `public.fact_transaction_item` | 1 row / transaction_guid + item_guid | item_amount; source_item_type; source_transaction_type | numeric(19,4); varchar(160); varchar | Item amount and types | 1.00 / Donation | Backend | [factTransactionItem.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionItem.sql) | [passthrough] Copies the `raw_import_cache.transactionItem` values under renamed columns; inner join to `warehouse_loader.fact_transaction_base`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_type_id | varchar(40) | Transaction type used to gate the item aggregate | POSS-Vista Ticket Purchase | Backend | [#L160-L161](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L160-L161) | [lookup/conditional] `public.dim_transaction_type.transaction_type_id` joined on the base row's `transaction_type_key` in `factTransaction.sql`; `warehouse_loader.fact_transaction_item_aggregate` is joined only when it is not `'Refund'`, so refund rows get NULL. The base table also supplies the rows loaded into `public.fact_transaction`. |
| `warehouse_loader.fact_payment_aggregate` | 1 row / transaction_guid | gross_transaction_amount | numeric(19,4) | Sum of payments | 42.50 | Derived | [#L10](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/factPaymentAggregate.sql#L10) | [aggregate] SUM(fp.transaction_amount), INNER JOIN dim_payment_instrument and dim_payment_type; upsert. |
| `warehouse_loader.fact_transaction_item_aggregate` | 1 row / transaction_guid | charity_amount | numeric(19,4) | Donation amount | 1.00 | Derived | [#L60-L75](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/factTransactionItemAggregate.sql#L60-L75) | [aggregate] SUM(item_amount) WHERE source_item_type='Donation'. |
| `public.fact_transaction` | 1 row / transaction_guid | gross_transaction_amount | numeric(19,4) | Gross excluding donation | 41.50 | Derived | [factTransaction.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql) | [derived] Purchases: fpa.gross - COALESCE(ftia.charity_amount,0). Refunds (ftia not joined): UPDATE to fpa.gross - COALESCE(fti.item_amount,0) for Donation items with source_transaction_type='Refund'. Refunds are negative. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | gross_transaction_amount | numeric(19,4) | Gross amount | 41.50 | Derived | [#L288](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L288) | [passthrough] Copies `gross_transaction_amount` from `public.fact_transaction`. |

</details>

## 075. `sales_fee_amount`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionItem`"]
  n1["`raw_import_cache.transaction`"]
  n2["`public.fact_transaction_item`"]
  n3["`warehouse_loader.fact_transaction_base`"]
  n4["`warehouse_loader.fact_transaction_item_aggregate`"]
  n5["`public.fact_transaction`"]
  n6["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n3
  n2 --> n4
  n3 --> n5
  n4 --> n5
  n5 --> n6
```

**Notes:** Temporary ETL tables excluded from the flow: `#transaction_item_aggregate`, which builds the item totals before the upsert into `warehouse_loader.fact_transaction_item_aggregate`. `warehouse_loader.fact_transaction_base` is shown because `public.dim_transaction_type`, joined on its `transaction_type_key`, decides whether the item aggregate is joined (refund rows get NULL).

<details>
<summary>Lineage table for sales_fee_amount</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionItem` | 1 row / transaction_guid + item_guid | Item_qy; SalesFee_at; ReservedFee_at; CardFee_at; Shipping_at; TotalAdmissions_qy | integer; numeric(10,4); numeric(10,4); numeric(10,4); numeric(10,4); integer | Per-admission fees and quantities | 2; 2.50; 0; 0; 0; 1 | Backend | [warehouse_raw_import_cache_transactionItem.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionItem.sql); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L16-L18) | [passthrough] From MSSQL `tblTransaction_Item` joined to `tblTransaction`; half-hourly window on the transaction `create_dm`. |
| `raw_import_cache.transaction` | 1 row / transaction_guid | Transaction_tp | varchar(40) | Transaction type | POSS-Vista Ticket Purchase | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L3); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] MSSQL `tblTransaction.Transaction_tp`; selects the transaction type key in the base load. |
| `public.fact_transaction_item` | 1 row / transaction_guid + item_guid | item_count; sales_fee_amount; reserved_fee_amount; card_fee_amount; shipping_fee_amount; admissions_count | integer; numeric(19,4); numeric(19,4); numeric(19,4); numeric(19,4); numeric(10,4) | Item fee components | 2 / 2.50 | Backend | [factTransactionItem.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionItem.sql) | [passthrough] Renames the raw columns. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_type_id | varchar(40) | Transaction type used to gate the item aggregate | POSS-Vista Ticket Purchase | Backend | [#L160-L161](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L160-L161) | [lookup/conditional] `public.dim_transaction_type.transaction_type_id` joined on the base row's `transaction_type_key` in `factTransaction.sql`; `warehouse_loader.fact_transaction_item_aggregate` is joined only when it is not `'Refund'`, so refund rows get NULL. The base table also supplies the rows loaded into `public.fact_transaction`. |
| `warehouse_loader.fact_transaction_item_aggregate` | 1 row / transaction_guid | item_fees_amount | numeric(19,4) | Total item fees | 5.00 | Derived | [#L33-L34](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/factTransactionItemAggregate.sql#L33-L34) | [aggregate] `SUM(item_count*admissions_count*(COALESCE(sales_fee,0)+COALESCE(reserved_fee,0)+COALESCE(card_fee,0)+COALESCE(shipping_fee,0)))`, Donation lines excluded. |
| `public.fact_transaction` | 1 row / transaction_guid | sales_fee_amount | numeric(19,4) | Sales + reserved + card + shipping fees | 5.00 | Derived | [#L124](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L124) | [lookup] ftia.item_fees_amount; NULL on Refund rows. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | sales_fee_amount | numeric(19,4) | Sales fee | 5.00 | Derived | [#L289](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L289) | [passthrough] Copies `sales_fee_amount` from `public.fact_transaction`. |

</details>

## 076. `waived_sales_fee_ticket_count`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionItem`"]
  n1["`raw_import_cache.transaction`"]
  n2["`public.fact_transaction_item`"]
  n3["`warehouse_loader.fact_transaction_base`"]
  n4["`warehouse_loader.fact_transaction_item_aggregate`"]
  n5["`public.fact_transaction`"]
  n6["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n3
  n2 --> n4
  n3 --> n5
  n4 --> n5
  n5 --> n6
```

**Notes:** Temporary ETL tables excluded from the flow: `#transaction_item_aggregate`, which builds the item totals before the upsert into `warehouse_loader.fact_transaction_item_aggregate`. `warehouse_loader.fact_transaction_base` is shown because `public.dim_transaction_type`, joined on its `transaction_type_key`, decides whether the item aggregate is joined (refund rows get NULL).

<details>
<summary>Lineage table for waived_sales_fee_ticket_count</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionItem` | 1 row / transaction_guid + item_guid | Item_qy; WaivedSalesFee_at; TotalAdmissions_qy | integer; numeric(10,4); integer | Qty, waived fee, admissions | 2; 1.50; 1 | Backend | [warehouse_raw_import_cache_transactionItem.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionItem.sql); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L16-L18) | [passthrough] From MSSQL `tblTransaction_Item` joined to `tblTransaction`; half-hourly window on the transaction `create_dm`. |
| `raw_import_cache.transaction` | 1 row / transaction_guid | Transaction_tp | varchar(40) | Transaction type | POSS-Vista Ticket Purchase | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L3); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] MSSQL `tblTransaction.Transaction_tp`; selects the transaction type key in the base load. |
| `public.fact_transaction_item` | 1 row / transaction_guid + item_guid | item_count; waived_sales_fee_amount; admissions_count | integer; numeric(19,4); numeric(10,4) | Item quantities and waived fee | 2; 1.50; 1 | Backend | [factTransactionItem.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionItem.sql) | [passthrough] Copies the `raw_import_cache.transactionItem` values under renamed columns; inner join to `warehouse_loader.fact_transaction_base`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_type_id | varchar(40) | Transaction type used to gate the item aggregate | POSS-Vista Ticket Purchase | Backend | [#L160-L161](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L160-L161) | [lookup/conditional] `public.dim_transaction_type.transaction_type_id` joined on the base row's `transaction_type_key` in `factTransaction.sql`; `warehouse_loader.fact_transaction_item_aggregate` is joined only when it is not `'Refund'`, so refund rows get NULL. The base table also supplies the rows loaded into `public.fact_transaction`. |
| `warehouse_loader.fact_transaction_item_aggregate` | 1 row / transaction_guid | fee_waiver_item_count | integer | Admissions with fee waived | 2 | Derived | [#L38](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/factTransactionItemAggregate.sql#L38) | [aggregate/conditional] `SUM(CASE WHEN waived_sales_fee_amount>0 THEN item_count*admissions_count ELSE 0 END)`, non-Donation. |
| `public.fact_transaction` | 1 row / transaction_guid | waived_sales_fee_ticket_count | integer | Waived-fee ticket count | 2 | Derived | [#L128](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L128) | [lookup] NULL on refunds. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | waived_sales_fee_ticket_count | numeric(19,4) | Waived sales fee ticket count | 2 | Derived | [#L290](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L290) | [passthrough] Copies `waived_sales_fee_ticket_count` from `public.fact_transaction`. |

</details>

## 077. `returned_amount`

```mermaid
flowchart TB
  n0["`raw_import_cache.refund`"]
  n1["`raw_import_cache.transactionCommitted`"]
  n2["`raw_import_cache.transactionRolledBack`"]
  n3["`warehouse_loader.fact_transaction_base`"]
  n4["`public.fact_return`"]
  n5["`warehouse_loader.fact_return_aggregate`"]
  n6["`public.fact_transaction`"]
  n7["`analytics.transactions_data_source`"]
  n0 --> n4
  n1 --> n3
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
```

**Notes:** Temporary ETL tables excluded from the flow: `#fact_return_aggregate`, built from all successful `public.fact_return` rows before the upsert into `warehouse_loader.fact_return_aggregate`. `warehouse_loader.fact_transaction_base` supplies the refund's `is_successful` flag, which decides which returns are summed.

<details>
<summary>Lineage table for returned_amount</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.refund` | 1 row / refund line (Refund_GUID + Transaction_GUID) | Refund_GUID; Transaction_GUID; Price_at; Reason_cd | varchar; varchar; numeric(19,4); varchar | Refund line (tblRefund); Transaction_GUID = purchase | 42.50 | Backend | [refund.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/refund.sql); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/refund.sql#L18-L20) | [passthrough] tblRefund joined to tblTransaction on t.Transaction_GUID = r.Refund_GUID; window on the refund's Create_dm. |
| `raw_import_cache.transactionCommitted` | 1 row / transaction_guid | transaction_guid | char(37) | Transaction id | — | Backend | [#L2](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L2); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L19-L21) | [passthrough] From MSSQL `tblTransactionCommitted`; the base load only tests whether a commit row joins. |
| `raw_import_cache.transactionRolledBack` | 1 row / transaction_guid | transaction_guid | char(37) | Transaction id | — | Backend | [#L2](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionRolledBack.sql#L2); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionRolledBack.sql#L18-L20) | [passthrough] From MSSQL `tblTransactionRolledBack`; the base load only tests whether a rollback row joins. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | is_successful | boolean | Refund transaction success flag | true | Derived | [#L195-L198](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L195-L198) | [conditional] `CASE WHEN tc.Transaction_GUID IS NOT NULL AND tr.Transaction_GUID IS NULL THEN TRUE ELSE FALSE END` on the refund's base row (as in 002). `public.fact_return.is_successful` copies it, and `warehouse_loader.fact_return_aggregate` sums only `fact_return` rows `WHERE is_successful`. |
| `public.fact_return` | 1 row / return_transaction_guid + purchase_transaction_guid + return_start_datetime + return_reason_code | return_amount; is_successful | numeric(10,4); boolean | Returned ticket amount per refund | 42.50 | Derived | [factReturn.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factReturn.sql) | [aggregate] SUM(r.Price_at) grouped by Refund_GUID, Transaction_GUID, Transaction_Create_dm, Reason_cd. is_successful comes from the refund's fact_transaction_base row. |
| `warehouse_loader.fact_return_aggregate` | 1 row / transaction_guid | returned_ticket_amount | numeric(19,4) | Total returned per purchase (keyed by the purchase transaction_guid) | 42.50 | Derived | [#L19](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/factReturnAggregate.sql#L19) | [aggregate] SUM(return_amount) over all fact_return WHERE is_successful; upsert. |
| `public.fact_transaction` | 1 row / transaction_guid | returned_amount | numeric(19,4) | Returned amount on the purchase row (positive) | 42.50 | Derived | [#L194](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L194) | [lookup] UPDATE from fra on transaction_guid = purchase_transaction_guid (no date filter). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | returned_amount | numeric(19,4) | Returned amount | 42.50 | Derived | [analyticsTransactionsDataSource.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql) | [passthrough/conditional] Inserted from ft. A post-insert UPDATE covers purchases with a return starting in [begin−72h, end). It runs when any of `returned_amount`, `returned_fee_amount` or `returned_charity_amount` differs from `public.fact_transaction` (each compared against `COALESCE(analytics value, 0)`), and then copies all three from `public.fact_transaction`, including NULLs. |

</details>

## 078. `returned_fee_amount`

```mermaid
flowchart TB
  n0["`raw_import_cache.refund`"]
  n1["`raw_import_cache.transactionCommitted`"]
  n2["`raw_import_cache.transactionRolledBack`"]
  n3["`warehouse_loader.fact_transaction_base`"]
  n4["`public.fact_return`"]
  n5["`warehouse_loader.fact_return_aggregate`"]
  n6["`public.fact_transaction`"]
  n7["`analytics.transactions_data_source`"]
  n0 --> n4
  n1 --> n3
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
```

**Notes:** Temporary ETL tables excluded from the flow: `#fact_return_aggregate`, built from all successful `public.fact_return` rows before the upsert into `warehouse_loader.fact_return_aggregate`. `warehouse_loader.fact_transaction_base` supplies the refund's `is_successful` flag, which decides which returns are summed.

<details>
<summary>Lineage table for returned_fee_amount</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.refund` | 1 row / refund line (Refund_GUID + Transaction_GUID) | Fee_at | numeric(19,4) | Refunded sales fee | 5.00 | Backend | [#L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/refund.sql#L6); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/refund.sql#L18-L20) | [passthrough] From MSSQL `tblRefund` joined to `tblTransaction` on `Refund_GUID`; window on the refund's create time. |
| `raw_import_cache.transactionCommitted` | 1 row / transaction_guid | transaction_guid | char(37) | Transaction id | — | Backend | [#L2](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L2); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L19-L21) | [passthrough] From MSSQL `tblTransactionCommitted`; the base load only tests whether a commit row joins. |
| `raw_import_cache.transactionRolledBack` | 1 row / transaction_guid | transaction_guid | char(37) | Transaction id | — | Backend | [#L2](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionRolledBack.sql#L2); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionRolledBack.sql#L18-L20) | [passthrough] From MSSQL `tblTransactionRolledBack`; the base load only tests whether a rollback row joins. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | is_successful | boolean | Refund transaction success flag | true | Derived | [#L195-L198](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L195-L198) | [conditional] `CASE WHEN tc.Transaction_GUID IS NOT NULL AND tr.Transaction_GUID IS NULL THEN TRUE ELSE FALSE END` on the refund's base row (as in 002). `public.fact_return.is_successful` copies it, and `warehouse_loader.fact_return_aggregate` sums only `fact_return` rows `WHERE is_successful`. |
| `public.fact_return` | 1 row / return_transaction_guid + purchase_transaction_guid + return_start_datetime + return_reason_code | return_fee_amount | numeric(10,4) | Refunded fee | 5.00 | Derived | [#L155](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factReturn.sql#L155) | [aggregate] SUM(r.Fee_at) only (reserved, card and shipping fees go to other columns). |
| `warehouse_loader.fact_return_aggregate` | 1 row / transaction_guid | returned_fee_amount | numeric(19,4) | Total refunded fee per purchase (keyed by the purchase transaction_guid) | 5.00 | Derived | [#L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/factReturnAggregate.sql#L20) | [aggregate] SUM(return_fee_amount) WHERE is_successful. |
| `public.fact_transaction` | 1 row / transaction_guid | returned_fee_amount | numeric(19,4) | Returned fee on purchase (positive) | 5.00 | Derived | [#L195](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L195) | [lookup] UPDATE on the purchase row from `warehouse_loader.fact_return_aggregate.returned_fee_amount`, matched on `purchase_transaction_guid` (no date filter). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | returned_fee_amount | numeric(19,4) | Returned fee amount | 5.00 | Derived | [analyticsTransactionsDataSource.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql) | [passthrough/conditional] As 077. |

</details>

## 079. `ticket_sales_amount`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionItem`"]
  n1["`raw_import_cache.transaction`"]
  n2["`public.fact_transaction_item`"]
  n3["`warehouse_loader.fact_transaction_base`"]
  n4["`warehouse_loader.fact_transaction_item_aggregate`"]
  n5["`public.fact_transaction`"]
  n6["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n3
  n2 --> n4
  n3 --> n5
  n4 --> n5
  n5 --> n6
```

**Notes:** Temporary ETL tables excluded from the flow: `#transaction_item_aggregate`, which builds the item totals before the upsert into `warehouse_loader.fact_transaction_item_aggregate`. `warehouse_loader.fact_transaction_base` is shown because `public.dim_transaction_type`, joined on its `transaction_type_key`, decides whether the item aggregate is joined (refund rows get NULL).

<details>
<summary>Lineage table for ticket_sales_amount</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionItem` | 1 row / transaction_guid + item_guid | Item_qy; Item_at; Item_tp | integer; numeric(10,4); varchar(160) | Qty, unit price, item type | 2 / 17.50 | Backend | [#L5-L7](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L5-L7); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L16-L18) | [passthrough] From MSSQL `tblTransaction_Item` joined to `tblTransaction`; half-hourly window on the transaction `create_dm`. |
| `raw_import_cache.transaction` | 1 row / transaction_guid | Transaction_tp | varchar(40) | Transaction type | POSS-Vista Ticket Purchase | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L3); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] MSSQL `tblTransaction.Transaction_tp`; selects the transaction type key in the base load. |
| `public.fact_transaction_item` | 1 row / transaction_guid + item_guid | item_count; item_amount; source_item_type | integer; numeric(19,4); varchar(160) | Qty and unit price | 2 / 17.50 | Backend | [factTransactionItem.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionItem.sql) | [passthrough] Copies the `raw_import_cache.transactionItem` values under renamed columns; inner join to `warehouse_loader.fact_transaction_base`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_type_id | varchar(40) | Transaction type used to gate the item aggregate | POSS-Vista Ticket Purchase | Backend | [#L160-L161](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L160-L161) | [lookup/conditional] `public.dim_transaction_type.transaction_type_id` joined on the base row's `transaction_type_key` in `factTransaction.sql`; `warehouse_loader.fact_transaction_item_aggregate` is joined only when it is not `'Refund'`, so refund rows get NULL. The base table also supplies the rows loaded into `public.fact_transaction`. |
| `warehouse_loader.fact_transaction_item_aggregate` | 1 row / transaction_guid | item_sales_amount | numeric(19,4) | Ticket sales | 35.00 | Derived | [#L32](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/factTransactionItemAggregate.sql#L32) | [aggregate] `SUM(item_count*item_amount)`, Donation lines excluded. |
| `public.fact_transaction` | 1 row / transaction_guid | ticket_sales_amount | numeric(19,4) | Ticket sales | 35.00 | Derived | [#L130](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L130) | [lookup] NULL on refunds. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | ticket_sales_amount | numeric(19,4) | Ticket sales amount | 35.00 | Derived | [#L294](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L294) | [passthrough] Copies `ticket_sales_amount` from `public.fact_transaction`. |

</details>

## 080. `waived_sales_fee_amount`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionItem`"]
  n1["`raw_import_cache.transaction`"]
  n2["`public.fact_transaction_item`"]
  n3["`warehouse_loader.fact_transaction_base`"]
  n4["`warehouse_loader.fact_transaction_item_aggregate`"]
  n5["`public.fact_transaction`"]
  n6["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n3
  n2 --> n4
  n3 --> n5
  n4 --> n5
  n5 --> n6
```

**Notes:** Temporary ETL tables excluded from the flow: `#transaction_item_aggregate`, which builds the item totals before the upsert into `warehouse_loader.fact_transaction_item_aggregate`. `warehouse_loader.fact_transaction_base` is shown because `public.dim_transaction_type`, joined on its `transaction_type_key`, decides whether the item aggregate is joined (refund rows get NULL).

<details>
<summary>Lineage table for waived_sales_fee_amount</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionItem` | 1 row / transaction_guid + item_guid | Item_qy; WaivedSalesFee_at; TotalAdmissions_qy | integer; numeric(10,4); integer | Per-admission amount | 1.50 | Backend | [warehouse_raw_import_cache_transactionItem.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionItem.sql); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L16-L18) | [passthrough] From MSSQL `tblTransaction_Item` joined to `tblTransaction`; half-hourly window on the transaction `create_dm`. |
| `raw_import_cache.transaction` | 1 row / transaction_guid | Transaction_tp | varchar(40) | Transaction type | POSS-Vista Ticket Purchase | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L3); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] MSSQL `tblTransaction.Transaction_tp`; selects the transaction type key in the base load. |
| `public.fact_transaction_item` | 1 row / transaction_guid + item_guid | item_count; waived_sales_fee_amount; admissions_count | integer; numeric(19,4); numeric(10,4) | Item amounts | 1.50 | Backend | [factTransactionItem.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionItem.sql) | [passthrough] Copies the `raw_import_cache.transactionItem` values under renamed columns; inner join to `warehouse_loader.fact_transaction_base`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_type_id | varchar(40) | Transaction type used to gate the item aggregate | POSS-Vista Ticket Purchase | Backend | [#L160-L161](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L160-L161) | [lookup/conditional] `public.dim_transaction_type.transaction_type_id` joined on the base row's `transaction_type_key` in `factTransaction.sql`; `warehouse_loader.fact_transaction_item_aggregate` is joined only when it is not `'Refund'`, so refund rows get NULL. The base table also supplies the rows loaded into `public.fact_transaction`. |
| `warehouse_loader.fact_transaction_item_aggregate` | 1 row / transaction_guid | item_waived_sales_fee_amount | numeric(19,4) | Total | 3.00 | Derived | [#L36](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/factTransactionItemAggregate.sql#L36) | [aggregate] `SUM(item_count*admissions_count*amount)`, non-Donation, no COALESCE. |
| `public.fact_transaction` | 1 row / transaction_guid | waived_sales_fee_amount | numeric(19,4) | Total | 3.00 | Derived | [#L126](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L126) | [lookup] NULL on refunds. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | waived_sales_fee_amount | numeric(19,4) | Total | 3.00 | Derived | [#L295](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L295) | [passthrough] Copies `waived_sales_fee_amount` from `public.fact_transaction`. |

</details>

## 081. `surcharge_fee_amount`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionItem`"]
  n1["`raw_import_cache.transaction`"]
  n2["`public.fact_transaction_item`"]
  n3["`warehouse_loader.fact_transaction_base`"]
  n4["`warehouse_loader.fact_transaction_item_aggregate`"]
  n5["`public.fact_transaction`"]
  n6["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n3
  n2 --> n4
  n3 --> n5
  n4 --> n5
  n5 --> n6
```

**Notes:** Temporary ETL tables excluded from the flow: `#transaction_item_aggregate`, which builds the item totals before the upsert into `warehouse_loader.fact_transaction_item_aggregate`. `warehouse_loader.fact_transaction_base` is shown because `public.dim_transaction_type`, joined on its `transaction_type_key`, decides whether the item aggregate is joined (refund rows get NULL).

<details>
<summary>Lineage table for surcharge_fee_amount</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionItem` | 1 row / transaction_guid + item_guid | Item_qy; SurchargeFee_at; TotalAdmissions_qy | integer; numeric(10,4); integer | Per-admission amount | 1.50 | Backend | [warehouse_raw_import_cache_transactionItem.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionItem.sql); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L16-L18) | [passthrough] From MSSQL `tblTransaction_Item` joined to `tblTransaction`; half-hourly window on the transaction `create_dm`. |
| `raw_import_cache.transaction` | 1 row / transaction_guid | Transaction_tp | varchar(40) | Transaction type | POSS-Vista Ticket Purchase | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L3); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] MSSQL `tblTransaction.Transaction_tp`; selects the transaction type key in the base load. |
| `public.fact_transaction_item` | 1 row / transaction_guid + item_guid | item_count; surcharge_fee_amount; admissions_count | integer; numeric(19,4); numeric(10,4) | Item amounts | 1.50 | Backend | [factTransactionItem.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionItem.sql) | [passthrough] Copies the `raw_import_cache.transactionItem` values under renamed columns; inner join to `warehouse_loader.fact_transaction_base`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_type_id | varchar(40) | Transaction type used to gate the item aggregate | POSS-Vista Ticket Purchase | Backend | [#L160-L161](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L160-L161) | [lookup/conditional] `public.dim_transaction_type.transaction_type_id` joined on the base row's `transaction_type_key` in `factTransaction.sql`; `warehouse_loader.fact_transaction_item_aggregate` is joined only when it is not `'Refund'`, so refund rows get NULL. The base table also supplies the rows loaded into `public.fact_transaction`. |
| `warehouse_loader.fact_transaction_item_aggregate` | 1 row / transaction_guid | item_surcharge_fee_amount | numeric(19,4) | Total | 3.00 | Derived | [#L35](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/factTransactionItemAggregate.sql#L35) | [aggregate] `SUM(item_count*admissions_count*amount)`, non-Donation, no COALESCE. |
| `public.fact_transaction` | 1 row / transaction_guid | surcharge_fee_amount | numeric(19,4) | Total | 3.00 | Derived | [#L125](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L125) | [lookup] NULL on refunds. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | surcharge_fee_amount | numeric(19,4) | Total | 3.00 | Derived | [#L297](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L297) | [passthrough] Copies `surcharge_fee_amount` from `public.fact_transaction`. |

</details>

## 082. `sales_fee_return_amount`

```mermaid
flowchart TB
  n0["`raw_import_cache.refund`"]
  n1["`public.fact_return`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

**Notes:** ETL uses temporary `#fact_return_lookup`, built from `public.fact_return`, before updating `public.fact_transaction`. Temporary ETL tables excluded from the flow: `#fact_return_lookup`.

<details>
<summary>Lineage table for sales_fee_return_amount</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.refund` | 1 row / refund line (Refund_GUID + Transaction_GUID) | Fee_at | numeric(19,4) | Refunded component | 5.00 | Backend | [#L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/refund.sql#L6); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/refund.sql#L18-L20) | [passthrough] tblRefund. Only the one mapped column feeds the field. |
| `public.fact_return` | 1 row / return_transaction_guid + purchase_transaction_guid + return_start_datetime + return_reason_code | return_fee_amount | numeric(10,4) | Refunded component per refund | 5.00 | Derived | [#L155](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factReturn.sql#L155) | [aggregate] SUM(raw col) grouped by Refund_GUID, Transaction_GUID, Transaction_Create_dm, Reason_cd. |
| `public.fact_transaction` | 1 row / transaction_guid | sales_fee_return_amount | numeric(19,4) | Return amount on the refund row (negative) | -5.00 | Derived | [#L202](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L202) | [derived] #fact_return_lookup (return_start_datetime in window), then UPDATE `= -frl.<col>` WHERE transaction_guid = return_transaction_guid. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | sales_fee_return_amount | numeric(19,4) | Return amount | -5.00 | Derived | [#L298](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L298) | [passthrough] Copies `fact_transaction.sales_fee_return_amount`. |

</details>

## 083. `surcharge_fee_return_amount`

```mermaid
flowchart TB
  n0["`raw_import_cache.refund`"]
  n1["`public.fact_return`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

**Notes:** ETL uses temporary `#fact_return_lookup`, built from `public.fact_return`, before updating `public.fact_transaction`. Temporary ETL tables excluded from the flow: `#fact_return_lookup`.

<details>
<summary>Lineage table for surcharge_fee_return_amount</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.refund` | 1 row / refund line (Refund_GUID + Transaction_GUID) | Surcharge_at | numeric(19,4) | Refunded component | 5.00 | Backend | [#L8](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/refund.sql#L8); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/refund.sql#L18-L20) | [passthrough] tblRefund. Only the one mapped column feeds the field. |
| `public.fact_return` | 1 row / return_transaction_guid + purchase_transaction_guid + return_start_datetime + return_reason_code | return_surcharge_amount | numeric(10,4) | Refunded component per refund | 5.00 | Derived | [#L157](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factReturn.sql#L157) | [aggregate] SUM(raw col) grouped by Refund_GUID, Transaction_GUID, Transaction_Create_dm, Reason_cd. |
| `public.fact_transaction` | 1 row / transaction_guid | surcharge_fee_return_amount | numeric(19,4) | Return amount on the refund row (negative) | -5.00 | Derived | [#L203](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L203) | [derived] #fact_return_lookup (return_start_datetime in window), then UPDATE `= -frl.<col>` WHERE transaction_guid = return_transaction_guid. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | surcharge_fee_return_amount | numeric(19,4) | Return amount | -5.00 | Derived | [#L299](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L299) | [passthrough] Copies `fact_transaction.surcharge_fee_return_amount`. |

</details>

## 084. `reservation_fee_return_amount`

```mermaid
flowchart TB
  n0["`raw_import_cache.refund`"]
  n1["`public.fact_return`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

**Notes:** ETL uses temporary `#fact_return_lookup`, built from `public.fact_return`, before updating `public.fact_transaction`. Temporary ETL tables excluded from the flow: `#fact_return_lookup`.

<details>
<summary>Lineage table for reservation_fee_return_amount</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.refund` | 1 row / refund line (Refund_GUID + Transaction_GUID) | ReservedFee_at | numeric(19,4) | Refunded component | 5.00 | Backend | [#L9](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/refund.sql#L9); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/refund.sql#L18-L20) | [passthrough] tblRefund. Only the one mapped column feeds the field. |
| `public.fact_return` | 1 row / return_transaction_guid + purchase_transaction_guid + return_start_datetime + return_reason_code | return_reservation_fee_amount | numeric(10,4) | Refunded component per refund | 5.00 | Derived | [#L158](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factReturn.sql#L158) | [aggregate] SUM(raw col) grouped by Refund_GUID, Transaction_GUID, Transaction_Create_dm, Reason_cd. |
| `public.fact_transaction` | 1 row / transaction_guid | reservation_fee_return_amount | numeric(19,4) | Return amount on the refund row (negative) | -5.00 | Derived | [#L204](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L204) | [derived] #fact_return_lookup (return_start_datetime in window), then UPDATE `= -frl.<col>` WHERE transaction_guid = return_transaction_guid. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | reservation_fee_return_amount | numeric(19,4) | Return amount | -5.00 | Derived | [#L300](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L300) | [passthrough] Copies `fact_transaction.reservation_fee_return_amount`. |

</details>

## 085. `tax_return_amount`

```mermaid
flowchart TB
  n0["`raw_import_cache.refund`"]
  n1["`public.fact_return`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

**Notes:** ETL uses temporary `#fact_return_lookup`, built from `public.fact_return`, before updating `public.fact_transaction`. Temporary ETL tables excluded from the flow: `#fact_return_lookup`.

<details>
<summary>Lineage table for tax_return_amount</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.refund` | 1 row / refund line (Refund_GUID + Transaction_GUID) | Tax_at | numeric(19,4) | Refunded component | 5.00 | Backend | [#L7](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/refund.sql#L7); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/refund.sql#L18-L20) | [passthrough] tblRefund. Only the one mapped column feeds the field. |
| `public.fact_return` | 1 row / return_transaction_guid + purchase_transaction_guid + return_start_datetime + return_reason_code | return_tax_amount | numeric(10,4) | Refunded component per refund | 5.00 | Derived | [#L156](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factReturn.sql#L156) | [aggregate] SUM(raw col) grouped by Refund_GUID, Transaction_GUID, Transaction_Create_dm, Reason_cd. |
| `public.fact_transaction` | 1 row / transaction_guid | tax_return_amount | numeric(19,4) | Return amount on the refund row (negative) | -5.00 | Derived | [#L205](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L205) | [derived] #fact_return_lookup (return_start_datetime in window), then UPDATE `= -frl.<col>` WHERE transaction_guid = return_transaction_guid. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | tax_return_amount | numeric(19,4) | Return amount | -5.00 | Derived | [#L301](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L301) | [passthrough] Copies `fact_transaction.tax_return_amount`. |

</details>

## 086. `card_fee_return_amount`

```mermaid
flowchart TB
  n0["`raw_import_cache.refund`"]
  n1["`public.fact_return`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

**Notes:** ETL uses temporary `#fact_return_lookup`, built from `public.fact_return`, before updating `public.fact_transaction`. Temporary ETL tables excluded from the flow: `#fact_return_lookup`.

<details>
<summary>Lineage table for card_fee_return_amount</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.refund` | 1 row / refund line (Refund_GUID + Transaction_GUID) | CardFee_at | numeric(19,4) | Refunded component | 5.00 | Backend | [#L12](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/refund.sql#L12); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/refund.sql#L18-L20) | [passthrough] tblRefund. Only the one mapped column feeds the field. |
| `public.fact_return` | 1 row / return_transaction_guid + purchase_transaction_guid + return_start_datetime + return_reason_code | return_card_fee_amount | numeric(10,4) | Refunded component per refund | 5.00 | Derived | [#L159](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factReturn.sql#L159) | [aggregate] SUM(raw col) grouped by Refund_GUID, Transaction_GUID, Transaction_Create_dm, Reason_cd. |
| `public.fact_transaction` | 1 row / transaction_guid | card_fee_return_amount | numeric(19,4) | Return amount on the refund row (negative) | -5.00 | Derived | [#L206](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L206) | [derived] #fact_return_lookup (return_start_datetime in window), then UPDATE `= -frl.<col>` WHERE transaction_guid = return_transaction_guid. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | card_fee_return_amount | numeric(19,4) | Return amount | -5.00 | Derived | [#L302](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L302) | [passthrough] Copies `fact_transaction.card_fee_return_amount`. |

</details>

## 087. `sales_fee_amount_for_returned_purchase`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionItem`"]
  n1["`raw_import_cache.refund`"]
  n2["`public.fact_transaction_item`"]
  n3["`public.fact_return`"]
  n4["`warehouse_loader.fact_transaction_item_aggregate`"]
  n5["`public.fact_transaction`"]
  n6["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n3
  n2 --> n4
  n3 --> n5
  n4 --> n5
  n5 --> n6
```

**Notes:** The refund/purchase link uses temporary `#fact_return_lookup`; the item branch uses the permanent transaction-item aggregate. Temporary ETL tables excluded from the flow: `#fact_return_lookup`. `#transaction_item_aggregate`, which builds the item aggregate, is also temporary and excluded.

<details>
<summary>Lineage table for sales_fee_amount_for_returned_purchase</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionItem` | 1 row / transaction_guid + item_guid | Item_qy; SalesFee_at; ReservedFee_at; CardFee_at; Shipping_at; TotalAdmissions_qy | integer; numeric(10,4); numeric(10,4); numeric(10,4); numeric(10,4); integer | Purchase item fees | 2.50 | Backend | [warehouse_raw_import_cache_transactionItem.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionItem.sql); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L16-L18) | [passthrough] From MSSQL `tblTransaction_Item` joined to `tblTransaction`; half-hourly window on the transaction `create_dm`. |
| `raw_import_cache.refund` | 1 row / refund line (Refund_GUID + Transaction_GUID) | Refund_GUID; Transaction_GUID | varchar(36); varchar(36) | Refund→purchase mapping | — | Backend | [#L3-L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/refund.sql#L3-L4); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/refund.sql#L18-L20) | [lookup] Supplies the refund-to-purchase mapping only. |
| `public.fact_transaction_item` | 1 row / transaction_guid + item_guid | item_count; sales_fee_amount; reserved_fee_amount; card_fee_amount; shipping_fee_amount; admissions_count | integer; numeric(19,4); numeric(19,4); numeric(19,4); numeric(19,4); numeric(10,4) | Purchase item fees | 2.50 | Backend | [factTransactionItem.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionItem.sql) | [passthrough] Copies the `raw_import_cache.transactionItem` values under renamed columns; inner join to `warehouse_loader.fact_transaction_base`. |
| `public.fact_return` | 1 row / return_transaction_guid + purchase_transaction_guid + return_start_datetime + return_reason_code | return_transaction_guid; purchase_transaction_guid | varchar; varchar | Refund→purchase mapping | — | ETL | [#L109-L110](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factReturn.sql#L109-L110) | [lookup] Supplies the refund-to-purchase mapping only. |
| `warehouse_loader.fact_transaction_item_aggregate` | 1 row / transaction_guid | item_fees_amount | numeric(19,4) | Purchase total fees | 5.00 | Derived | [#L33-L34](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/factTransactionItemAggregate.sql#L33-L34) | [aggregate] As 075. |
| `public.fact_transaction` | 1 row / transaction_guid | sales_fee_amount_for_returned_purchase | numeric(19,4) | Original purchase's fees, on the refund row (positive) | 5.00 | Derived | [#L217](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L217) | [lookup] #fact_return_lookup joined to ftia on purchase_transaction_guid; UPDATE refund row = ftia.item_fees_amount. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | sales_fee_amount_for_returned_purchase | numeric(19,4) | Sales fee amount for returned purchase | 5.00 | Derived | [#L303](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L303) | [passthrough] Copies `sales_fee_amount_for_returned_purchase` from `public.fact_transaction`. |

</details>

## 088. `property_id`

```mermaid
flowchart TB
  n0["`raw_import_cache.transaction`"]
  n1["`raw_import_cache.refund`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
```

**Notes:** `public.dim_property` is joined to `public.fact_transaction`. A refund with blank `Property_nm` uses the parent purchase property. Since DE-12108 (merged Nov 25 and Dec 1, 2026), both `Fandango` and `Fandango USA` map to the property ID `Fandango US`. Rows loaded before that change keep the old value, `Fandango USA`. Dimension value column(s): `public.dim_property.property_id`.

<details>
<summary>Lineage table for property_id</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transaction` | 1 row / transaction_guid | Property_nm | varchar(60) | Property on the transaction | Fandango | Backend | [#L19](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L19); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] From MSSQL `tblTransaction`. |
| `raw_import_cache.refund` | 1 row / refund line (Refund_GUID + Transaction_GUID) | Refund_GUID; Transaction_GUID | varchar(36); varchar(36) | Refund→parent purchase mapping | — | Backend | [#L3-L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/refund.sql#L3-L4); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/refund.sql#L18-L20) | [lookup] Supplies the refund-to-purchase mapping only. |
| `public.fact_transaction` | 1 row / transaction_guid | property_id | varchar(60) | Property id | Fandango US | Backend | [#L364-L365](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L364-L365) | [lookup/conditional] `public.dim_property.property_id` joined on `property_key`. The dimension inserts `TRIM(Property_nm)`, with `Fandango` and `Fandango USA` mapped to `Fandango US` since DE-12108; rows loaded before that change keep `Fandango USA`. `property_key` is set in `warehouse_loader.fact_transaction_base`: a refund with blank `Property_nm` uses its parent purchase's `Property_nm` (through `raw_import_cache.refund`), `Fandango` and `Fandango USA` are mapped to `Fandango US` (since DE-12108), and unmatched values use the `property_id = ''` row. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | property_id | varchar(60) | Property id | Fandango US | Backend | [#L304](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L304) | [lookup] dim_property.property_id. |

</details>

## 089. `pos_reference_cd`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionCommitted`"]
  n1["`warehouse_loader.fact_transaction_base`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

**Notes:** The commit row is joined only when its `Create_dm` is in [begin−10 minutes, end+30 days].

<details>
<summary>Lineage table for pos_reference_cd</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionCommitted` | 1 row / transaction_guid | pos_reference_cd | varchar | POS reference code | /v3/orders/1270290387 | Backend | [#L7](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L7); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L19-L21) | [passthrough] Reads `pos_reference_cd` from `tblTransactionCommitted`; joined by transaction GUID within the commit load window. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | pos_reference_cd | varchar(40) | POS reference code | /v3/orders/1270290387 | Backend | [#L241](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L241) | [passthrough] Copies `pos_reference_cd` from `raw_import_cache.transactionCommitted`. |
| `public.fact_transaction` | 1 row / transaction_guid | pos_reference_cd | varchar(40) | POS reference code | /v3/orders/1270290387 | Backend | [#L134](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L134) | [passthrough] Copies `pos_reference_cd` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | pos_reference_cd | varchar(40) | POS reference code | /v3/orders/1270290387 | Backend | [#L306](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L306) | [passthrough] Copies `pos_reference_cd` from `public.fact_transaction`. |

</details>

## 090. `braintree_merchant_id`

```mermaid
flowchart TB
  n0["`raw_import_cache.theater`"]
  n1["`public.fact_transaction`"]
  n2["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
```

**Notes:** `public.dim_theater` joins `public.fact_transaction`. The type-1 update writes the latest non-null merchant ID from the theater's `raw_import_cache.theater` history to every theater version (a change also creates a new version), so the value is not point-in-time. Value column: `public.dim_theater.braintree_merchant_id`. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for braintree_merchant_id</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.theater` | 1 row / Theater_pkey per update | Braintree_Merchant_id | varchar(60) | Theater merchant id (tblTheater) | AMC_instant | Backend | [#L69](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/theater.sql#L69); [#L20-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/theater.sql#L20-L22) | [passthrough] MSSQL `tblTheater.Braintree_Merchant_id`, hourly create/update window. |
| `public.fact_transaction` | 1 row / transaction_guid | braintree_merchant_id | varchar(60) | Braintree merchant id | AMC_instant | Backend | [#L352-L353](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L352-L353) | [lookup] `public.dim_theater.braintree_merchant_id` joined on `theater_key`. Type-1: the latest non-null value in the theater's raw history is written to every version (a change also creates a new version), so it is not point-in-time. `theater_key` is set in `warehouse_loader.fact_transaction_base` where `raw_import_cache.transactionPerformanceAttribute.Theater_pkey = dim_theater.theater_id` and `transaction.Create_dm` is in [`effective_datetime`, `expiration_datetime`); unmatched rows use the Unknown theater row (`theater_id` NULL). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | braintree_merchant_id | varchar(60) | Merchant id | AMC_instant | Backend | [#L307](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L307) | [lookup] `ft.theater_key = dim_theater.theater_key` (L352-353); selects `tht.braintree_merchant_id`. Latest type-1 value, not point-in-time. |

</details>

## 091. `taxable_sales_fee_amount`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionItem`"]
  n1["`raw_import_cache.refund`"]
  n2["`raw_import_cache.transaction`"]
  n3["`public.fact_transaction_item`"]
  n4["`public.fact_return`"]
  n5["`warehouse_loader.fact_transaction_base`"]
  n6["`warehouse_loader.fact_transaction_item_aggregate`"]
  n7["`public.fact_transaction`"]
  n8["`analytics.transactions_data_source`"]
  n0 --> n3
  n1 --> n4
  n2 --> n5
  n3 --> n6
  n4 --> n7
  n5 --> n7
  n6 --> n7
  n7 --> n8
```

**Notes:** Purchase rows take the item-aggregate value. Refund rows are then updated with the negated `public.fact_return.taxable_sales_fee_amount` through temporary `#fact_return_lookup` (return_start_datetime in the batch window). Temporary ETL tables excluded from the flow: `#fact_return_lookup`, `#transaction_item_aggregate`. `warehouse_loader.fact_transaction_base` is shown because `public.dim_transaction_type`, joined on its `transaction_type_key`, decides whether the item aggregate is joined (refund rows get NULL).

<details>
<summary>Lineage table for taxable_sales_fee_amount</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionItem` | 1 row / transaction_guid + item_guid | taxable_at | numeric(10,4) | Taxable sales fee | 2.50 | Backend | [#L19](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L19); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L16-L18) | [passthrough] From MSSQL `tblTransaction_Item` joined to `tblTransaction`; half-hourly window on the transaction `create_dm`. |
| `raw_import_cache.refund` | 1 row / refund line (Refund_GUID + Transaction_GUID) | taxable_at | numeric(19,4) | Refunded taxable fee | 2.50 | Backend | [#L16](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/refund.sql#L16); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/refund.sql#L18-L20) | [passthrough] From MSSQL `tblRefund` joined to `tblTransaction` on `Refund_GUID`; window on the refund's create time. |
| `raw_import_cache.transaction` | 1 row / transaction_guid | Transaction_tp | varchar(40) | Transaction type | POSS-Vista Ticket Purchase | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L3); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] MSSQL `tblTransaction.Transaction_tp`; selects the transaction type key in the base load. |
| `public.fact_transaction_item` | 1 row / transaction_guid + item_guid | taxable_sales_fee_amount | numeric(10,4) | Taxable sales fee | 2.50 | Backend | [#L98](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionItem.sql#L98) | [passthrough] Copies the `raw_import_cache.transactionItem` values under renamed columns; inner join to `warehouse_loader.fact_transaction_base`. |
| `public.fact_return` | 1 row / return_transaction_guid + purchase_transaction_guid + return_start_datetime + return_reason_code | taxable_sales_fee_amount | numeric(10,4) | Refunded taxable fee | 2.50 | Derived | [#L186](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factReturn.sql#L186) | [aggregate] SUM(r.taxable_at). |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_type_id | varchar(40) | Transaction type used to gate the item aggregate | POSS-Vista Ticket Purchase | Backend | [#L160-L161](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L160-L161) | [lookup/conditional] `public.dim_transaction_type.transaction_type_id` joined on the base row's `transaction_type_key` in `factTransaction.sql`; `warehouse_loader.fact_transaction_item_aggregate` is joined only when it is not `'Refund'`, so refund rows get NULL. The base table also supplies the rows loaded into `public.fact_transaction`. |
| `warehouse_loader.fact_transaction_item_aggregate` | 1 row / transaction_guid | item_taxable_sales_fee_amount | numeric(10,4) | Taxable fee total | 2.50 | Derived | [#L40](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/factTransactionItemAggregate.sql#L40) | [aggregate] SUM(taxable_sales_fee_amount), not multiplied by item_count; non-Donation. |
| `public.fact_transaction` | 1 row / transaction_guid | taxable_sales_fee_amount | numeric(10,4) | Taxable fee (purchase +, refund −) | 2.50 / -2.50 | Derived | [factTransaction.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql) | [lookup/derived] Purchases: ftia.item_taxable_sales_fee_amount. Refunds: UPDATE = -frl.return_taxable_sales_fee_amount. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | taxable_sales_fee_amount | numeric(19,4) | Taxable sales fee amount | 2.50 | Derived | [#L308](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L308) | [passthrough] Copies `taxable_sales_fee_amount` from `public.fact_transaction`. |

</details>

## 092. `sales_fee_tax_amount`

```mermaid
flowchart TB
  n0["`data_lake.salestaxtransaction`"]
  n1["`raw_import_cache.stgsalestaxtransaction`"]
  n2["`raw_import_cache.stgsalestaxtransaction_unmatched`"]
  n3["`raw_import_cache.transaction`"]
  n4["`public.fact_transaction`"]
  n5["`public.fact_sales_fee_tax`"]
  n6["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n1 --> n5
  n2 --> n5
  n3 --> n4
  n4 --> n5
  n5 --> n6
```

**Notes:** Temporary `#NEW_TRANSACTIONS` (line item 1, latest load_date per document, matched to `public.fact_transaction`) supports the tax load, and `#transactionSalesTax` (180-day lag window) supports the Analytics update; both are excluded from the permanent flow. `public.dim_transaction_type` is joined to `public.fact_transaction` on `transaction_type_key`; its `transaction_type_id` decides the Refund/Exchange branch of the tax load. Temporary `#salestax_transaction` and `#salestaxtransaction_parquet` (in `transactions.sql`) build `data_lake.salestaxtransaction` from the Vertex result file; both are excluded from the permanent flow.

<details>
<summary>Lineage table for sales_fee_tax_amount</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `data_lake.salestaxtransaction` | 1 row / document_number + lineitem_number + load_date | document_number; lineitem_number; total_lineitem_tax; load_date; status | varchar(50); int; numeric(19,4); varchar; varchar(50) | Vertex sales-tax results in the data lake | 0.35 | Third-party | [#L31-L64](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions.sql#L31-L64) | [conditional] The Vertex result file is copied into a temporary table; rows with a blank `error_text` are unloaded as Parquet to the data-lake path that this external table reads, with `load_date` set to the load time. |
| `raw_import_cache.stgsalestaxtransaction` | 1 row / document_number + lineitem_number + load_date | document_number; lineitem_number; total_lineitem_tax; load_date | varchar; int; numeric(19,4); timestamp | Staged Vertex rows | 0.35 | Third-party | [transactions_load.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql) | [conditional] Loaded from `data_lake.salestaxtransaction` (Vertex results) where status='OK', document_number is not like `%_con`/`%_tkt`, and load_date > last_max_date; `document_number` is upper-cased. Unmatched rows are kept in `_unmatched` and retried next run. |
| `raw_import_cache.stgsalestaxtransaction_unmatched` | 1 row / document_number + lineitem_number + load_date | document_number; lineitem_number; total_lineitem_tax; load_date | varchar; int; numeric(19,4); timestamp | Unmatched Vertex rows, retried each run | 0.35 | Third-party | [transactions_load.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql) | [conditional] Earlier staged rows with no matching `public.fact_transaction`; unioned with the stage (excluding `%_CON`/`%_TKT`), retried each run and deleted once matched. Rows staged in `raw_import_cache.stgsalestaxtransaction` that find no matching transaction are inserted here. |
| `raw_import_cache.transaction` | 1 row / transaction_guid | transaction_guid; Transaction_tp | char(37); varchar(40) | Transaction id and type | —; POSS-Vista Ticket Purchase | Backend | [#L2-L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L2-L3); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] From MSSQL `tblTransaction`; `Transaction_tp` is the raw value behind `public.fact_transaction.transaction_type_key` (set in the base load), which joins `dim_transaction_type`. |
| `public.fact_transaction` | 1 row / transaction_guid | transaction_guid; transaction_type_id | varchar(36); varchar(40) | Transaction matched to the Vertex document; its transaction type | —; POSS-Vista Ticket Purchase | ETL | [#L159-L160](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L159-L160) | [lookup/conditional] INNER JOIN on `document_number = fact_transaction.transaction_guid` (`document_number` is upper-cased when staged); `public.dim_transaction_type.transaction_type_id`, joined on the matched row's `transaction_type_key`, decides the Refund/Exchange branch. Unmatched staged rows stay in `stgsalestaxtransaction_unmatched` for the next run. |
| `public.fact_sales_fee_tax` | 1 row / transaction_guid | sales_fee_tax_amount | numeric(19,4) | Sales-fee tax on purchases | 0.35 | Third-party/Derived | [#L254](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L254) | [conditional] lineitem_number=1, latest load_date, INNER JOIN fact_transaction; = total_lineitem_tax when type NOT IN (Refund, Exchange), else NULL. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | sales_fee_tax_amount | numeric(19,4) | Sales fee tax amount | 0.35 | Third-party/Derived | [#L329](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L329); [#L614-L628](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L614-L628) | [lookup] Half-hourly insert LEFT JOINs fact_sales_fee_tax on transaction_guid. The salestax DAG UPDATEs the same columns for rows whose `transaction_end_datetime_los_angeles` is in the 180-day lag window. |

</details>

## 093. `returned_sales_fee_tax_amount`

```mermaid
flowchart TB
  n0["`data_lake.salestaxtransaction`"]
  n1["`raw_import_cache.stgsalestaxtransaction`"]
  n2["`raw_import_cache.stgsalestaxtransaction_unmatched`"]
  n3["`raw_import_cache.transaction`"]
  n4["`raw_import_cache.refund`"]
  n5["`public.fact_transaction`"]
  n6["`public.fact_sales_fee_tax (refund row)`"]
  n7["`public.fact_return`"]
  n8["`public.fact_sales_fee_tax (purchase row)`"]
  n9["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n1 --> n6
  n2 --> n6
  n3 --> n5
  n4 --> n7
  n5 --> n6
  n6 --> n8
  n7 --> n8
  n8 --> n9
```

**Notes:** This is a purchase-row rollup through `public.fact_return` (the same UPDATE is repeated over `public.fact_concession_return` for concession purchases). Line-item-1 rows reach `public.fact_sales_fee_tax` through temporary `#NEW_TRANSACTIONS`; temporary `#transactionSalesTax` supports the Analytics update. `public.dim_transaction_type` is joined to `public.fact_transaction` on `transaction_type_key`; its `transaction_type_id` decides the Refund/Exchange branch of the tax load. Temporary `#salestax_transaction` and `#salestaxtransaction_parquet` (in `transactions.sql`) build `data_lake.salestaxtransaction` from the Vertex result file; both are excluded from the permanent flow.

<details>
<summary>Lineage table for returned_sales_fee_tax_amount</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `data_lake.salestaxtransaction` | 1 row / document_number + lineitem_number + load_date | document_number; lineitem_number; total_lineitem_tax; load_date; status | varchar(50); int; numeric(19,4); varchar; varchar(50) | Vertex sales-tax results in the data lake | 0.35 | Third-party | [#L31-L64](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions.sql#L31-L64) | [conditional] The Vertex result file is copied into a temporary table; rows with a blank `error_text` are unloaded as Parquet to the data-lake path that this external table reads, with `load_date` set to the load time. |
| `raw_import_cache.stgsalestaxtransaction` | 1 row / document_number + lineitem_number + load_date | document_number; lineitem_number; total_lineitem_tax; load_date | varchar; int; numeric(19,4); timestamp | Staged Vertex rows | 0.35 | Third-party | [transactions_load.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql) | [conditional] Loaded from `data_lake.salestaxtransaction` (Vertex results) where status='OK', document_number is not like `%_con`/`%_tkt`, and load_date > last_max_date; `document_number` is upper-cased. Unmatched rows are kept in `_unmatched` and retried next run. |
| `raw_import_cache.stgsalestaxtransaction_unmatched` | 1 row / document_number + lineitem_number + load_date | document_number; lineitem_number; total_lineitem_tax; load_date | varchar; int; numeric(19,4); timestamp | Unmatched Vertex rows, retried each run | 0.35 | Third-party | [transactions_load.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql) | [conditional] Earlier staged rows with no matching `public.fact_transaction`; unioned with the stage (excluding `%_CON`/`%_TKT`), retried each run and deleted once matched. Rows staged in `raw_import_cache.stgsalestaxtransaction` that find no matching transaction are inserted here. |
| `raw_import_cache.transaction` | 1 row / transaction_guid | transaction_guid; Transaction_tp | char(37); varchar(40) | Transaction id and type | —; POSS-Vista Ticket Purchase | Backend | [#L2-L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L2-L3); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] From MSSQL `tblTransaction`; `Transaction_tp` is the raw value behind `public.fact_transaction.transaction_type_key` (set in the base load), which joins `dim_transaction_type`. |
| `raw_import_cache.refund` | 1 row / refund line (Refund_GUID + Transaction_GUID) | Refund_GUID; Transaction_GUID | varchar(36); varchar(36) | Refund → purchase mapping | — | Backend | [#L3-L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/refund.sql#L3-L4); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/refund.sql#L18-L20) | [lookup] From MSSQL `tblRefund`; supplies the refund-to-purchase mapping grouped into `public.fact_return`. |
| `public.fact_transaction` | 1 row / transaction_guid | transaction_guid; transaction_type_id | varchar(36); varchar(40) | Transaction matched to the Vertex document; its transaction type | —; POSS-Vista Ticket Purchase | ETL | [#L159-L160](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L159-L160) | [lookup/conditional] INNER JOIN on `document_number = fact_transaction.transaction_guid` (`document_number` is upper-cased when staged); `public.dim_transaction_type.transaction_type_id`, joined on the matched row's `transaction_type_key`, decides the Refund/Exchange branch. Unmatched staged rows stay in `stgsalestaxtransaction_unmatched` for the next run. |
| `public.fact_sales_fee_tax` | 1 row / transaction_guid | sales_fee_tax_return_amount | numeric(19,4) | Sales-fee tax on refund/exchange rows | -0.35 | Third-party/Derived | [#L256](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L256) | [conditional] `= total_lineitem_tax` on Refund/Exchange rows (see 094); this refund-side value is rolled up to the purchase row. |
| `public.fact_return` | 1 row / return_transaction_guid + purchase_transaction_guid + return_start_datetime + return_reason_code | return_transaction_guid; purchase_transaction_guid | varchar; varchar | Refund↔purchase mapping | — | ETL | [#L109-L110](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factReturn.sql#L109-L110) | [lookup] Supplies the refund-to-purchase mapping only. |
| `public.fact_sales_fee_tax` | 1 row / transaction_guid | returned_sales_fee_tax_amount | numeric(19,4) | Tax returned against the purchase (positive) | 0.35 | Derived | [transactions_load.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql) | [aggregate] -SUM(NVL(refunds' sales_fee_tax_return_amount,0)), NULL if none; purchase rows in the lag window. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | returned_sales_fee_tax_amount | numeric(19,4) | Returned sales fee tax amount | 0.35 | Third-party/Derived | [#L330](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L330); [#L614-L628](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L614-L628) | [lookup] Half-hourly insert LEFT JOINs fact_sales_fee_tax on transaction_guid. The salestax DAG UPDATEs the same columns for rows whose `transaction_end_datetime_los_angeles` is in the 180-day lag window. |

</details>

## 094. `sales_fee_tax_return_amount`

```mermaid
flowchart TB
  n0["`data_lake.salestaxtransaction`"]
  n1["`raw_import_cache.stgsalestaxtransaction`"]
  n2["`raw_import_cache.stgsalestaxtransaction_unmatched`"]
  n3["`raw_import_cache.transaction`"]
  n4["`public.fact_transaction`"]
  n5["`public.fact_sales_fee_tax`"]
  n6["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n1 --> n5
  n2 --> n5
  n3 --> n4
  n4 --> n5
  n5 --> n6
```

**Notes:** Temporary `#NEW_TRANSACTIONS` (line item 1, latest load_date per document, matched to `public.fact_transaction`) supports the tax load, and `#transactionSalesTax` (180-day lag window) supports the Analytics update; both are excluded from the permanent flow. `public.dim_transaction_type` is joined to `public.fact_transaction` on `transaction_type_key`; its `transaction_type_id` decides the Refund/Exchange branch of the tax load. Temporary `#salestax_transaction` and `#salestaxtransaction_parquet` (in `transactions.sql`) build `data_lake.salestaxtransaction` from the Vertex result file; both are excluded from the permanent flow.

<details>
<summary>Lineage table for sales_fee_tax_return_amount</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `data_lake.salestaxtransaction` | 1 row / document_number + lineitem_number + load_date | document_number; lineitem_number; total_lineitem_tax; load_date; status | varchar(50); int; numeric(19,4); varchar; varchar(50) | Vertex sales-tax results in the data lake | 0.35 | Third-party | [#L31-L64](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions.sql#L31-L64) | [conditional] The Vertex result file is copied into a temporary table; rows with a blank `error_text` are unloaded as Parquet to the data-lake path that this external table reads, with `load_date` set to the load time. |
| `raw_import_cache.stgsalestaxtransaction` | 1 row / document_number + lineitem_number + load_date | document_number; lineitem_number; total_lineitem_tax; load_date | varchar; int; numeric(19,4); timestamp | Staged Vertex rows | 0.35 | Third-party | [transactions_load.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql) | [conditional] Loaded from `data_lake.salestaxtransaction` (Vertex results) where status='OK', document_number is not like `%_con`/`%_tkt`, and load_date > last_max_date; `document_number` is upper-cased. Unmatched rows are kept in `_unmatched` and retried next run. |
| `raw_import_cache.stgsalestaxtransaction_unmatched` | 1 row / document_number + lineitem_number + load_date | document_number; lineitem_number; total_lineitem_tax; load_date | varchar; int; numeric(19,4); timestamp | Unmatched Vertex rows, retried each run | 0.35 | Third-party | [transactions_load.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql) | [conditional] Earlier staged rows with no matching `public.fact_transaction`; unioned with the stage (excluding `%_CON`/`%_TKT`), retried each run and deleted once matched. Rows staged in `raw_import_cache.stgsalestaxtransaction` that find no matching transaction are inserted here. |
| `raw_import_cache.transaction` | 1 row / transaction_guid | transaction_guid; Transaction_tp | char(37); varchar(40) | Transaction id and type | —; POSS-Vista Ticket Purchase | Backend | [#L2-L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L2-L3); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] From MSSQL `tblTransaction`; `Transaction_tp` is the raw value behind `public.fact_transaction.transaction_type_key` (set in the base load), which joins `dim_transaction_type`. |
| `public.fact_transaction` | 1 row / transaction_guid | transaction_guid; transaction_type_id | varchar(36); varchar(40) | Transaction matched to the Vertex document; its transaction type | —; POSS-Vista Ticket Purchase | ETL | [#L159-L160](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L159-L160) | [lookup/conditional] INNER JOIN on `document_number = fact_transaction.transaction_guid` (`document_number` is upper-cased when staged); `public.dim_transaction_type.transaction_type_id`, joined on the matched row's `transaction_type_key`, decides the Refund/Exchange branch. Unmatched staged rows stay in `stgsalestaxtransaction_unmatched` for the next run. |
| `public.fact_sales_fee_tax` | 1 row / transaction_guid | sales_fee_tax_return_amount | numeric(19,4) | Sales-fee tax on refund/exchange rows | -0.35 | Third-party/Derived | [#L256](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L256) | [conditional] = total_lineitem_tax when type IN (Refund, Exchange). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | sales_fee_tax_return_amount | numeric(19,4) | Sales fee tax return amount | -0.35 | Third-party/Derived | [#L331](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L331); [#L614-L628](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L614-L628) | [lookup] Half-hourly insert LEFT JOINs fact_sales_fee_tax on transaction_guid. The salestax DAG UPDATEs the same columns for rows whose `transaction_end_datetime_los_angeles` is in the 180-day lag window. |

</details>

## 095. `sales_fee_tax_amount_for_returned_purchase`

```mermaid
flowchart TB
  n0["`data_lake.salestaxtransaction`"]
  n1["`raw_import_cache.stgsalestaxtransaction`"]
  n2["`raw_import_cache.stgsalestaxtransaction_unmatched`"]
  n3["`raw_import_cache.transaction`"]
  n4["`raw_import_cache.refund`"]
  n5["`public.fact_transaction`"]
  n6["`public.fact_sales_fee_tax (purchase row)`"]
  n7["`public.fact_return`"]
  n8["`public.fact_sales_fee_tax (refund row)`"]
  n9["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n1 --> n6
  n2 --> n6
  n3 --> n5
  n4 --> n7
  n5 --> n6
  n6 --> n8
  n7 --> n8
  n8 --> n9
```

**Notes:** This refund field copies the original purchase's sales-fee tax through `public.fact_return` (the same UPDATE is repeated over `public.fact_concession_return` for concession refunds). Line-item-1 rows reach `public.fact_sales_fee_tax` through temporary `#NEW_TRANSACTIONS`; temporary `#transactionSalesTax` supports the Analytics update. `public.dim_transaction_type` is joined to `public.fact_transaction` on `transaction_type_key`; its `transaction_type_id` decides the Refund/Exchange branch of the tax load. Temporary `#salestax_transaction` and `#salestaxtransaction_parquet` (in `transactions.sql`) build `data_lake.salestaxtransaction` from the Vertex result file; both are excluded from the permanent flow.

<details>
<summary>Lineage table for sales_fee_tax_amount_for_returned_purchase</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `data_lake.salestaxtransaction` | 1 row / document_number + lineitem_number + load_date | document_number; lineitem_number; total_lineitem_tax; load_date; status | varchar(50); int; numeric(19,4); varchar; varchar(50) | Vertex sales-tax results in the data lake | 0.35 | Third-party | [#L31-L64](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions.sql#L31-L64) | [conditional] The Vertex result file is copied into a temporary table; rows with a blank `error_text` are unloaded as Parquet to the data-lake path that this external table reads, with `load_date` set to the load time. |
| `raw_import_cache.stgsalestaxtransaction` | 1 row / document_number + lineitem_number + load_date | document_number; lineitem_number; total_lineitem_tax; load_date | varchar; int; numeric(19,4); timestamp | Staged Vertex rows | 0.35 | Third-party | [transactions_load.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql) | [conditional] Loaded from `data_lake.salestaxtransaction` (Vertex results) where status='OK', document_number is not like `%_con`/`%_tkt`, and load_date > last_max_date; `document_number` is upper-cased. Unmatched rows are kept in `_unmatched` and retried next run. |
| `raw_import_cache.stgsalestaxtransaction_unmatched` | 1 row / document_number + lineitem_number + load_date | document_number; lineitem_number; total_lineitem_tax; load_date | varchar; int; numeric(19,4); timestamp | Unmatched Vertex rows, retried each run | 0.35 | Third-party | [transactions_load.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql) | [conditional] Earlier staged rows with no matching `public.fact_transaction`; unioned with the stage (excluding `%_CON`/`%_TKT`), retried each run and deleted once matched. Rows staged in `raw_import_cache.stgsalestaxtransaction` that find no matching transaction are inserted here. |
| `raw_import_cache.transaction` | 1 row / transaction_guid | transaction_guid; Transaction_tp | char(37); varchar(40) | Transaction id and type | —; POSS-Vista Ticket Purchase | Backend | [#L2-L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L2-L3); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] From MSSQL `tblTransaction`; `Transaction_tp` is the raw value behind `public.fact_transaction.transaction_type_key` (set in the base load), which joins `dim_transaction_type`. |
| `raw_import_cache.refund` | 1 row / refund line (Refund_GUID + Transaction_GUID) | Refund_GUID; Transaction_GUID | varchar(36); varchar(36) | Refund → purchase mapping | — | Backend | [#L3-L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/refund.sql#L3-L4); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/refund.sql#L18-L20) | [lookup] From MSSQL `tblRefund`; supplies the refund-to-purchase mapping grouped into `public.fact_return`. |
| `public.fact_transaction` | 1 row / transaction_guid | transaction_guid; transaction_type_id | varchar(36); varchar(40) | Transaction matched to the Vertex document; its transaction type | —; POSS-Vista Ticket Purchase | ETL | [#L159-L160](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L159-L160) | [lookup/conditional] INNER JOIN on `document_number = fact_transaction.transaction_guid` (`document_number` is upper-cased when staged); `public.dim_transaction_type.transaction_type_id`, joined on the matched row's `transaction_type_key`, decides the Refund/Exchange branch. Unmatched staged rows stay in `stgsalestaxtransaction_unmatched` for the next run. |
| `public.fact_sales_fee_tax` | 1 row / transaction_guid | sales_fee_tax_amount | numeric(19,4) | Sales-fee tax on the original purchase | 0.35 | Third-party/Derived | [#L254](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L254) | [conditional] `= total_lineitem_tax` on non-Refund/Exchange rows (see 092); copied to the refund through `public.fact_return`. |
| `public.fact_return` | 1 row / return_transaction_guid + purchase_transaction_guid + return_start_datetime + return_reason_code | return_transaction_guid; purchase_transaction_guid | varchar; varchar | Refund↔purchase mapping | — | ETL | [#L109-L110](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factReturn.sql#L109-L110) | [lookup] Supplies the refund-to-purchase mapping only. |
| `public.fact_sales_fee_tax` | 1 row / transaction_guid | sales_fee_tax_amount_for_returned_purchase | numeric(19,4) | Purchase's sales-fee tax, on the refund row | 0.35 | Derived | [transactions_load.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql) | [lookup] = purchase FST.sales_fee_tax_amount via fact_return; lag window. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | sales_fee_tax_amount_for_returned_purchase | numeric(19,4) | Sales fee tax amount for returned purchase | 0.35 | Third-party/Derived | [#L332](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L332); [#L614-L628](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L614-L628) | [lookup] Half-hourly insert LEFT JOINs fact_sales_fee_tax on transaction_guid. The salestax DAG UPDATEs the same columns for rows whose `transaction_end_datetime_los_angeles` is in the 180-day lag window. |

</details>

## 096. `is_test`

```mermaid
flowchart TB
  n0["`raw_import_cache.transaction`"]
  n1["`raw_import_cache.transactionCustomer`"]
  n2["`raw_import_cache.testEmailAddress`"]
  n3["`raw_import_cache.testTransactionEmailList`"]
  n4["`raw_import_cache.theater`"]
  n5["`warehouse_loader.fact_transaction_base`"]
  n6["`public.fact_transaction`"]
  n7["`analytics.transactions_data_source`"]
  n0 --> n5
  n1 --> n5
  n2 --> n5
  n3 --> n5
  n4 --> n5
  n5 --> n6
  n6 --> n7
```

**Notes:** `public.dim_theater.pdi_id` is checked by the `is_test` calculation in `warehouse_loader.fact_transaction_base`. The field also uses transaction and customer test indicators and the test-email lists. `public.dim_transaction_type.transaction_type_id` (reached through the base row's `transaction_type_key`, from `raw_import_cache.transaction.Transaction_tp`) is also checked for `'Fandango Test Ticket Purchase'`. Both dimensions are joined in the base load; they are omitted from the flow, and their values appear on the `warehouse_loader.fact_transaction_base` row. Temporary ETL tables used to build `public.dim_theater`, excluded from the flow: `#temp_theater_raw_ranked_records`, `#temp_new_records_on_type2_columns`, `#temp_latest_updates_on_type1_columns`, `#temp_theater_type1totype2` and `#temp_purchase_channel_status`.

<details>
<summary>Lineage table for is_test</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transaction` | 1 row / transaction_guid | Test_bt; Transaction_tp | boolean; varchar(40) | Source test flag; transaction type | false; Fandango Test Ticket Purchase | Backend | [warehouse_raw_import_cache_transaction.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] From MSSQL `tblTransaction`. |
| `raw_import_cache.transactionCustomer` | 1 row / transaction_guid | Email_nm | varchar | Customer email | user@example.com | Backend | [#L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionCustomer.sql#L22); [#L19-L26](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionCustomer.sql#L19-L26) | [passthrough] From MSSQL `tblTransaction` customer columns; the base load joins it only when its `Create_dm` is in [begin, end] or NULL. |
| `raw_import_cache.testEmailAddress` | 1 row / email_address | email_address; activation_datetime; expiration_datetime | varchar(320); timestamp; timestamp | Test email allowlist | tester@example.com | Backend |  | [passthrough] Load source not in this repo. |
| `raw_import_cache.testTransactionEmailList` | 1 row / TestTransactionEmailList_id | Email_tx; Active_bt; Pattern_bt | varchar(100); boolean; boolean | Test email list / regex patterns | qa(.+)@fandango.com | Backend | [warehouse_raw_import_cache_testTransactionEmailList.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/extractTicketingTables/warehouse_raw_import_cache_testTransactionEmailList.sql); [#L4-L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_daily/sql/copyTicketingTables/warehouse_raw_import_cache_testTransactionEmailList.sql#L4-L6) | [passthrough] Full reload of tblTestTransactionEmailList. |
| `raw_import_cache.theater` | 1 row / Theater_pkey per update | Pdiid | varchar(12) | Theater PDI id | AVSTA | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/theater.sql#L3); [#L20-L22](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/theater.sql#L20-L22) | [passthrough] MSSQL `tblTheater.Pdiid`; raw value behind `dim_theater.pdi_id`, which the base load checks for test theaters. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | pdi_id; transaction_type_id | varchar(6); varchar(40) | Theater PDI id and transaction type checked by the test rules | AVSTA; Fandango Test Ticket Purchase | Backend | [#L314-L319](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L314-L319) | [lookup] `public.dim_theater.pdi_id` (theater version valid at transaction create time, matched on `transactionPerformanceAttribute.Theater_pkey`) and `public.dim_transaction_type.transaction_type_id` (matched exactly on `raw_import_cache.transaction.Transaction_tp`) are joined in the base load and feed the `is_test` rule. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | is_test | boolean | Test transaction flag | false | Derived | [#L226-L240](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L226-L240) | [conditional] TRUE if test_bt; or dt.pdi_id IN ('AVSTA','FVSTA','TVSTA'); or email ILIKE 'loadtester_%@fandango.com' / 'qadotcom_%@gmail.com'; or (customer row joined when its `Create_dm` is in [begin, end] or NULL) email in testEmailAddress (activation ≤ begin_date, expiration ≥ end_date); or email in the active non-pattern list; or email LIKE an active pattern (`(.+)`→`%`); or transaction_type_id = 'Fandango Test Ticket Purchase'. Else FALSE. |
| `public.fact_transaction` | 1 row / transaction_guid | is_test | boolean | Test flag | false | Derived | [#L131](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L131) | [passthrough] Copies `is_test` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | is_test | boolean | Test flag | false | Derived | [#L309](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L309) | [passthrough] Copies `is_test` from `public.fact_transaction`. |

</details>

## 097. `devicetype`

```mermaid
flowchart TB
  n0["`raw_import_cache.transaction`"]
  n1["`warehouse_loader.fact_transaction_base`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

<details>
<summary>Lineage table for devicetype</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transaction` | 1 row / transaction_guid | devicetype_cd | varchar(60) | Device type code | iosHandheld | Backend | [#L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L21); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] Reads `devicetype_cd` from `raw_import_cache.transaction`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | devicetype | varchar(60) | Device type | iosHandheld | Backend | [#L242](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L242) | [passthrough] Copies `devicetype_cd` from `raw_import_cache.transaction`. |
| `public.fact_transaction` | 1 row / transaction_guid | devicetype | varchar(60) | Device type recorded for the transaction | iosHandheld | Backend | [#L136](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L136) | [passthrough] Copies `devicetype` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | devicetype | varchar(60) | Device type | iosHandheld | Backend | [#L310](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L310) | [passthrough] Copies `devicetype` from `public.fact_transaction`. |

</details>

## 098. `is_fanclub`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionAttribute`"]
  n1["`warehouse_loader.fact_transaction_base`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

<details>
<summary>Lineage table for is_fanclub</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionAttribute` | 1 row / transaction_guid + attribute_nm | attribute_nm | varchar(255) | Attribute key | FanClubStatus | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionAttribute.sql#L3); [transactionAttribute.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionAttribute.sql) | [lookup] Filter `attribute_nm = 'FanClubStatus'` (case-sensitive), attribute `Create_dm` in [begin-10min, end+10min). |
| `raw_import_cache.transactionAttribute` | 1 row / transaction_guid + attribute_nm | value_tx | varchar(512) | Fan club status | Active | Backend | [#L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionAttribute.sql#L4); [transactionAttribute.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionAttribute.sql) | [passthrough] Supplies the status value. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | is_fanclub | boolean | Fanclub transaction flag | true | Derived | [#L243-L244](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L243-L244) | [conditional] `CASE WHEN ta.value_tx IN ('Active','Trial','OverdueTrial','Overdue') THEN TRUE ELSE FALSE`. Missing attribute → FALSE. |
| `public.fact_transaction` | 1 row / transaction_guid | is_fanclub | boolean | Whether the transaction is associated with fanclub | true | Derived | [#L137](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L137) | [passthrough] Copies `is_fanclub` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | is_fanclub | boolean | Fanclub flag | true | Derived | [#L311](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L311) | [passthrough] Copies `ft.is_fanclub`. |

</details>

## 099. `waived_fanclub_fee_amount`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionItem`"]
  n1["`raw_import_cache.transaction`"]
  n2["`public.fact_transaction_item`"]
  n3["`warehouse_loader.fact_transaction_base`"]
  n4["`warehouse_loader.fact_transaction_item_aggregate`"]
  n5["`public.fact_transaction`"]
  n6["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n3
  n2 --> n4
  n3 --> n5
  n4 --> n5
  n5 --> n6
```

**Notes:** Temporary ETL tables excluded from the flow: `#transaction_item_aggregate`, which builds the item totals before the upsert into `warehouse_loader.fact_transaction_item_aggregate`. `warehouse_loader.fact_transaction_base` is shown because `public.dim_transaction_type`, joined on its `transaction_type_key`, decides whether the item aggregate is joined (refund rows get NULL).

<details>
<summary>Lineage table for waived_fanclub_fee_amount</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionItem` | 1 row / transaction_guid + item_guid | Item_qy | integer | Item quantity | 2 | Backend | [#L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L6); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L16-L18) | [passthrough] From `tblTransaction_Item.Item_qy`. |
| `raw_import_cache.transactionItem` | 1 row / transaction_guid + item_guid | ReservedFee_at | numeric(10,4) | Reserved (fan club waived) fee per admission | 1.50 | Backend | [#L11](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L11); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L16-L18) | [passthrough] From `tblTransaction_Item.ReservedFee_at`. |
| `raw_import_cache.transactionItem` | 1 row / transaction_guid + item_guid | TotalAdmissions_qy | integer | Admissions per item | 1 | Backend | [#L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L20); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L16-L18) | [passthrough] From `tblTransaction_Item.TotalAdmissions_qy`. |
| `raw_import_cache.transaction` | 1 row / transaction_guid | Transaction_tp | varchar(40) | Transaction type | POSS-Vista Ticket Purchase | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L3); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] MSSQL `tblTransaction.Transaction_tp`; selects the transaction type key in the base load. |
| `public.fact_transaction_item` | 1 row / transaction_guid + item_guid | item_count | integer | Item quantity | 2 | Backend | [#L87](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionItem.sql#L87) | [passthrough] `ti.Item_qy AS item_count`. |
| `public.fact_transaction_item` | 1 row / transaction_guid + item_guid | reserved_fee_amount | numeric(19,4) | Reserved fee per admission | 1.50 | Backend | [#L93](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionItem.sql#L93) | [passthrough] `ti.ReservedFee_at AS reserved_fee_amount`. |
| `public.fact_transaction_item` | 1 row / transaction_guid + item_guid | admissions_count | numeric(10,4) | Admissions per item | 1 | Backend | [#L99](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionItem.sql#L99) | [passthrough] `ti.totaladmissions_qy AS admissions_count`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_type_id | varchar(40) | Transaction type used to gate the item aggregate | POSS-Vista Ticket Purchase | Backend | [#L160-L161](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L160-L161) | [lookup/conditional] `public.dim_transaction_type.transaction_type_id` joined on the base row's `transaction_type_key` in `factTransaction.sql`; `warehouse_loader.fact_transaction_item_aggregate` is joined only when it is not `'Refund'`, so refund rows get NULL. The base table also supplies the rows loaded into `public.fact_transaction`. |
| `warehouse_loader.fact_transaction_item_aggregate` | 1 row / transaction_guid | fanclub_waived_sales_fee_amount | numeric(19,4) | Fanclub waived fee amount | 3.00 | Derived | [#L37](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/factTransactionItemAggregate.sql#L37) | [aggregate] `SUM(item_count * admissions_count * COALESCE(reserved_fee_amount,0))` over items with `source_item_type <> 'Donation'`, by transaction_guid. |
| `public.fact_transaction` | 1 row / transaction_guid | waived_fanclub_fee_amount | numeric(19,4) | Fanclub waived fee amount | 3.00 | Derived | [#L127](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L127) | [lookup] `ftia.fanclub_waived_sales_fee_amount`. The FTIA join applies only when `transaction_type_id != 'Refund'`, so refund rows are NULL. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | waived_fanclub_fee_amount | numeric(19,4) | Waived fanclub fee amount | 3.00 | Derived | [#L296](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L296) | [passthrough] Copies `ft.waived_fanclub_fee_amount`. |

</details>

## 100. `waived_fanclub_fee_ticket_count`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionItem`"]
  n1["`raw_import_cache.transaction`"]
  n2["`public.fact_transaction_item`"]
  n3["`warehouse_loader.fact_transaction_base`"]
  n4["`warehouse_loader.fact_transaction_item_aggregate`"]
  n5["`public.fact_transaction`"]
  n6["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n3
  n2 --> n4
  n3 --> n5
  n4 --> n5
  n5 --> n6
```

**Notes:** Temporary ETL tables excluded from the flow: `#transaction_item_aggregate`, which builds the item totals before the upsert into `warehouse_loader.fact_transaction_item_aggregate`. `warehouse_loader.fact_transaction_base` is shown because `public.dim_transaction_type`, joined on its `transaction_type_key`, decides whether the item aggregate is joined (refund rows get NULL).

<details>
<summary>Lineage table for waived_fanclub_fee_ticket_count</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionItem` | 1 row / transaction_guid + item_guid | Item_qy | integer | Item quantity | 2 | Backend | [#L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L6); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L16-L18) | [passthrough] From `tblTransaction_Item.Item_qy`. |
| `raw_import_cache.transactionItem` | 1 row / transaction_guid + item_guid | ReservedFee_at | numeric(10,4) | Reserved fee per admission | 1.50 | Backend | [#L11](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L11); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L16-L18) | [passthrough] From `tblTransaction_Item.ReservedFee_at`. |
| `raw_import_cache.transactionItem` | 1 row / transaction_guid + item_guid | TotalAdmissions_qy | integer | Admissions per item | 1 | Backend | [#L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L20); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L16-L18) | [passthrough] From `tblTransaction_Item.TotalAdmissions_qy`. |
| `raw_import_cache.transaction` | 1 row / transaction_guid | Transaction_tp | varchar(40) | Transaction type | POSS-Vista Ticket Purchase | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L3); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] MSSQL `tblTransaction.Transaction_tp`; selects the transaction type key in the base load. |
| `public.fact_transaction_item` | 1 row / transaction_guid + item_guid | item_count | integer | Item quantity | 2 | Backend | [#L87](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionItem.sql#L87) | [passthrough] `ti.Item_qy`. |
| `public.fact_transaction_item` | 1 row / transaction_guid + item_guid | reserved_fee_amount | numeric(19,4) | Reserved fee per admission | 1.50 | Backend | [#L93](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionItem.sql#L93) | [passthrough] `ti.ReservedFee_at`. |
| `public.fact_transaction_item` | 1 row / transaction_guid + item_guid | admissions_count | numeric(10,4) | Admissions per item | 1 | Backend | [#L99](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionItem.sql#L99) | [passthrough] `ti.totaladmissions_qy`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_type_id | varchar(40) | Transaction type used to gate the item aggregate | POSS-Vista Ticket Purchase | Backend | [#L160-L161](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L160-L161) | [lookup/conditional] `public.dim_transaction_type.transaction_type_id` joined on the base row's `transaction_type_key` in `factTransaction.sql`; `warehouse_loader.fact_transaction_item_aggregate` is joined only when it is not `'Refund'`, so refund rows get NULL. The base table also supplies the rows loaded into `public.fact_transaction`. |
| `warehouse_loader.fact_transaction_item_aggregate` | 1 row / transaction_guid | fanclub_fee_waiver_item_count | integer | Fanclub waived-fee admissions | 2 | Derived | [#L39](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/factTransactionItemAggregate.sql#L39) | [aggregate/conditional] `SUM(CASE WHEN reserved_fee_amount > 0 THEN item_count * admissions_count ELSE 0 END)`, non-Donation items. Counts admissions (tickets), not line items. |
| `public.fact_transaction` | 1 row / transaction_guid | waived_fanclub_fee_ticket_count | integer | Fanclub waived-fee ticket count | 2 | Derived | [#L129](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L129) | [lookup] `ftia.fanclub_fee_waiver_item_count`. NULL on Refund rows (FTIA not joined). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | waived_fanclub_fee_ticket_count | integer | Waived fanclub fee ticket count | 2 | Derived | [#L291](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L291) | [passthrough] Copies `ft.waived_fanclub_fee_ticket_count`. |

</details>

## 101. `charity_amount`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionItem`"]
  n1["`raw_import_cache.transaction`"]
  n2["`public.fact_transaction_item`"]
  n3["`warehouse_loader.fact_transaction_base`"]
  n4["`warehouse_loader.fact_transaction_item_aggregate`"]
  n5["`public.fact_transaction`"]
  n6["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n3
  n2 --> n4
  n3 --> n5
  n4 --> n5
  n5 --> n6
```

**Notes:** Temporary ETL tables excluded from the flow: `#transaction_item_aggregate`, which builds the item totals before the upsert into `warehouse_loader.fact_transaction_item_aggregate`. `warehouse_loader.fact_transaction_base` is shown because `public.dim_transaction_type`, joined on its `transaction_type_key`, decides whether the item aggregate is joined (refund rows get NULL).

<details>
<summary>Lineage table for charity_amount</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionItem` | 1 row / transaction_guid + item_guid | Item_at | numeric(10,4) | Item amount | 1.00 | Backend | [#L7](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L7); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L16-L18) | [passthrough] From `tblTransaction_Item.Item_at`. |
| `raw_import_cache.transactionItem` | 1 row / transaction_guid + item_guid | Item_tp | varchar(160) | Item type code | Donation | Backend | [#L5](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L5); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L16-L18) | [passthrough] From `tblTransaction_Item.Item_tp`. |
| `raw_import_cache.transaction` | 1 row / transaction_guid | Transaction_tp | varchar(40) | Transaction type | POSS-Vista Ticket Purchase | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L3); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] MSSQL `tblTransaction.Transaction_tp`; selects the transaction type key in the base load. |
| `public.fact_transaction_item` | 1 row / transaction_guid + item_guid | item_amount | numeric(19,4) | Item amount | 1.00 | Backend | [#L88](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionItem.sql#L88) | [passthrough] `ti.Item_at AS item_amount`. |
| `public.fact_transaction_item` | 1 row / transaction_guid + item_guid | source_item_type | varchar(160) | Raw item type | Donation | Backend | [#L101](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionItem.sql#L101) | [passthrough] `ti.item_tp AS source_item_type`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_type_id | varchar(40) | Transaction type used to gate the item aggregate | POSS-Vista Ticket Purchase | Backend | [#L160-L161](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L160-L161) | [lookup/conditional] `public.dim_transaction_type.transaction_type_id` joined on the base row's `transaction_type_key` in `factTransaction.sql`; `warehouse_loader.fact_transaction_item_aggregate` is joined only when it is not `'Refund'`, so refund rows get NULL. The base table also supplies the rows loaded into `public.fact_transaction`. |
| `warehouse_loader.fact_transaction_item_aggregate` | 1 row / transaction_guid | charity_amount | numeric(19,4) | Donation amount | 1.00 | Derived | [#L60-L75](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/factTransactionItemAggregate.sql#L60-L75) | [aggregate] `SUM(item_amount)` where `source_item_type = 'Donation'`, by transaction_guid. No item_count multiplier. |
| `public.fact_transaction` | 1 row / transaction_guid | charity_amount | numeric(19,4) | Charity donation amount | 1.00 | Derived | [#L138](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L138) | [lookup] `ftia.charity_amount`. NULL on Refund rows. The same value is subtracted from `gross_transaction_amount` (FT L123). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | charity_amount | numeric(19,4) | Charity amount | 1.00 | Derived | [#L312](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L312) | [passthrough] Copies `ft.charity_amount`. |

</details>

## 102. `true_gross_transaction_amount`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionPayment`"]
  n1["`public.fact_payment`"]
  n2["`warehouse_loader.fact_payment_aggregate`"]
  n3["`public.fact_transaction`"]
  n4["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
```

**Notes:** The payment aggregate uses `public.dim_payment_instrument` and `public.dim_payment_type` as side checks; these dimensions are not shown in the permanent flow. Temporary ETL tables excluded from the flow: `#fact_payment_aggregate`, built before the upsert into `warehouse_loader.fact_payment_aggregate`. `public.fact_payment` loads only payments whose transaction is in `warehouse_loader.fact_transaction_base` (so Subscription Purchase rows are excluded); the base table filters rows and is not shown in the flow.

<details>
<summary>Lineage table for true_gross_transaction_amount</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionPayment` | 1 row / transaction_guid + payment_guid | Transaction_at | numeric(10,4) | Payment amount | 43.50 | Backend | [#L26](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionPayment.sql#L26); [#L33-L51](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionPayment.sql#L33-L51) | [passthrough] From `tblTransaction_Payment.Transaction_at`. |
| `public.fact_payment` | 1 row / transaction_guid + payment_guid | transaction_amount | numeric(19,4) | Payment amount | 43.50 | Backend | [#L266](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factPayment.sql#L266) | [passthrough] `tp.Transaction_at AS transaction_amount`, for payments joined to `fact_transaction_base` in the batch window. |
| `warehouse_loader.fact_payment_aggregate` | 1 row / transaction_guid | gross_transaction_amount | numeric(19,4) | Gross payment amount | 43.50 | Derived | [#L10](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/factPaymentAggregate.sql#L10) | [aggregate] `SUM(transaction_amount)` by transaction_guid, after INNER JOIN `dim_payment_instrument` → `dim_payment_type` (`original_payment_type_key`). Payments without a matching instrument or type are dropped. |
| `public.fact_transaction` | 1 row / transaction_guid | true_gross_transaction_amount | numeric(19,4) | Gross payment total, including charity | 43.50 | Derived | [#L139](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L139) | [lookup] `fpa.gross_transaction_amount`. No charity deduction, unlike `gross_transaction_amount` (L123). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | true_gross_transaction_amount | numeric(19,4) | Gross including charity | 43.50 | Derived | [#L313](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L313) | [passthrough] Copies `ft.true_gross_transaction_amount`. |

</details>

## 103. `returned_charity_amount`

```mermaid
flowchart TB
  n0["`raw_import_cache.refund`"]
  n1["`raw_import_cache.transactionCommitted`"]
  n2["`raw_import_cache.transactionRolledBack`"]
  n3["`warehouse_loader.fact_transaction_base`"]
  n4["`public.fact_return`"]
  n5["`warehouse_loader.fact_return_aggregate`"]
  n6["`public.fact_transaction`"]
  n7["`analytics.transactions_data_source`"]
  n0 --> n4
  n1 --> n3
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
```

**Notes:** Temporary ETL tables excluded from the flow: `#fact_return_aggregate`, built from all successful `public.fact_return` rows before the upsert into `warehouse_loader.fact_return_aggregate`. `warehouse_loader.fact_transaction_base` supplies the refund's `is_successful` flag, which decides which returns are summed.

<details>
<summary>Lineage table for returned_charity_amount</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.refund` | 1 row / refund line (Refund_GUID + Transaction_GUID) | donation_at | numeric(19,4) | Refunded donation amount | 1.00 | Backend | [#L19](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/refund.sql#L19); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/refund.sql#L18-L20) | [passthrough] From `tblRefund.Donation_at` (tblRefund ⨝ tblTransaction on Refund_GUID). |
| `raw_import_cache.transactionCommitted` | 1 row / transaction_guid | transaction_guid | char(37) | Transaction id | — | Backend | [#L2](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L2); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionCommitted.sql#L19-L21) | [passthrough] From MSSQL `tblTransactionCommitted`; the base load only tests whether a commit row joins. |
| `raw_import_cache.transactionRolledBack` | 1 row / transaction_guid | transaction_guid | char(37) | Transaction id | — | Backend | [#L2](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionRolledBack.sql#L2); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionRolledBack.sql#L18-L20) | [passthrough] From MSSQL `tblTransactionRolledBack`; the base load only tests whether a rollback row joins. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | is_successful | boolean | Refund transaction success flag | true | Derived | [#L195-L198](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L195-L198) | [conditional] `CASE WHEN tc.Transaction_GUID IS NOT NULL AND tr.Transaction_GUID IS NULL THEN TRUE ELSE FALSE END` on the refund's base row (as in 002). `public.fact_return.is_successful` copies it, and `warehouse_loader.fact_return_aggregate` sums only `fact_return` rows `WHERE is_successful`. |
| `public.fact_return` | 1 row / return_transaction_guid + purchase_transaction_guid + return_start_datetime + return_reason_code | return_charity_amount | numeric(19,4) | Refunded charity per return | 1.00 | Derived | [#L188](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factReturn.sql#L188) | [aggregate] `SUM(r.donation_at)` grouped by Refund_GUID, Transaction_GUID, Transaction_Create_dm, Reason_cd. |
| `warehouse_loader.fact_return_aggregate` | 1 row / transaction_guid | returned_charity_amount | numeric(19,4) | Total refunded charity per purchase (keyed by the purchase transaction_guid) | 1.00 | Derived | [#L26](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/factReturnAggregate.sql#L26) | [aggregate] `SUM(return_charity_amount)` over `fact_return WHERE is_successful`, by purchase_transaction_guid. Not negated. |
| `public.fact_transaction` | 1 row / transaction_guid | returned_charity_amount | numeric(19,4) | Returned charity on the purchase row | 1.00 | Derived | [#L196](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L196) | [lookup] UPDATE purchase row `= fra.returned_charity_amount` (positive). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | returned_charity_amount | numeric(19,4) | Returned charity amount | 1.00 | Derived | [analyticsTransactionsDataSource.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql) | [passthrough/conditional] INSERT `ft.returned_charity_amount`. A post-insert UPDATE covers purchases with a return starting in [begin−72h, end). It runs when any of `returned_amount`, `returned_fee_amount` or `returned_charity_amount` differs from `public.fact_transaction` (each compared against `COALESCE(analytics value, 0)`), and then copies all three from `public.fact_transaction`, including NULLs. |

</details>

## 104. `charity_return_amount`

```mermaid
flowchart TB
  n0["`raw_import_cache.refund`"]
  n1["`public.fact_return`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

**Notes:** Temporary `#fact_return_lookup` takes `public.fact_return` rows whose `return_start_datetime` is in the batch window before the refund-row update. Temporary ETL tables excluded from the flow: `#fact_return_lookup`.

<details>
<summary>Lineage table for charity_return_amount</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.refund` | 1 row / refund line (Refund_GUID + Transaction_GUID) | donation_at | numeric(19,4) | Refunded donation amount | 0.81 | Backend | [#L19](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/refund.sql#L19); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/refund.sql#L18-L20) | [passthrough] From `tblRefund.Donation_at`. |
| `public.fact_return` | 1 row / return_transaction_guid + purchase_transaction_guid + return_start_datetime + return_reason_code | return_charity_amount | numeric(19,4) | Refunded charity per return | 0.81 | Derived | [#L188](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factReturn.sql#L188) | [aggregate] `SUM(r.donation_at)` per return group. |
| `public.fact_transaction` | 1 row / transaction_guid | charity_return_amount | numeric(19,4) | Charity returned, on the refund row | -0.81 | Derived | [#L208](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L208) | [derived] Updates the refund row from the aggregated return amount in the batch window; negates the returned amount. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | charity_return_amount | numeric(19,4) | Charity return amount | -0.81 | Derived | [#L315](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L315) | [passthrough] Copies `ft.charity_return_amount`. |

</details>

## 105. `is_buynow`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionAttribute`"]
  n1["`warehouse_loader.fact_transaction_base`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

<details>
<summary>Lineage table for is_buynow</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionAttribute` | 1 row / transaction_guid + attribute_nm | attribute_nm | varchar(255) | Attribute key | IsBuyNowOrder | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionAttribute.sql#L3); [transactionAttribute.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionAttribute.sql) | [lookup] Filter `attribute_nm = 'IsBuyNowOrder'`, Create_dm ±10 min. |
| `raw_import_cache.transactionAttribute` | 1 row / transaction_guid + attribute_nm | value_tx | varchar(512) | Buy-now indicator | true | Backend | [#L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionAttribute.sql#L4); [transactionAttribute.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionAttribute.sql) | [passthrough] Supplies the value. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | is_buynow | boolean | Buy-now transaction flag | true | Derived | [#L245-L246](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L245-L246) | [conditional] TRUE only when `attribute_nm='IsBuyNowOrder' AND value_tx='true'` (case-sensitive), else FALSE. |
| `public.fact_transaction` | 1 row / transaction_guid | is_buynow | boolean | Whether the transaction used Buy Now | true | Derived | [#L140](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L140) | [passthrough] Copies `is_buynow`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | is_buynow | boolean | Buy-now flag | true | Derived | [#L318](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L318) | [passthrough] Copies `ft.is_buynow`. |

</details>

## 106. `charity_name`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionAttribute`"]
  n1["`warehouse_loader.fact_transaction_base`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

**Notes:** Reads `value_tx` for the `CharityName` attribute; the attribute join uses the transaction creation-time window.

<details>
<summary>Lineage table for charity_name</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionAttribute` | 1 row / transaction_guid + attribute_nm | attribute_nm | varchar(255) | Attribute key that identifies the value | CharityName | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionAttribute.sql#L3); [transactionAttribute.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionAttribute.sql) | [lookup] Selects the meaning of `value_tx` in `raw_import_cache.transactionAttribute`. |
| `raw_import_cache.transactionAttribute` | 1 row / transaction_guid + attribute_nm | value_tx | varchar(512) | Attribute value selected by Attribute_nm | Academy Museum of Motion Pictures | Backend | [#L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionAttribute.sql#L4); [transactionAttribute.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionAttribute.sql) | [passthrough] Reads `value_tx` for the matching attribute name from `raw_import_cache.transactionAttribute`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | charity_name | varchar(256) | Charity name | Academy Museum of Motion Pictures | Backend | [#L247](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L247) | [passthrough] Reads `CharityName` from `raw_import_cache.transactionAttribute`. |
| `public.fact_transaction` | 1 row / transaction_guid | charity_name | varchar(256) | Charity name associated with the transaction | Academy Museum of Motion Pictures | Backend | [#L141](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L141) | [passthrough] Copies `charity_name` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | charity_name | varchar(256) | Charity name | Academy Museum of Motion Pictures | Backend | [#L316](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L316) | [passthrough] Copies `charity_name` from `public.fact_transaction`. |

</details>

## 107. `partner_defined_data_value`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionAttribute`"]
  n1["`warehouse_loader.fact_transaction_base`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

**Notes:** Reads `value_tx` for the `PartnerDefinedData` attribute; the attribute join uses the transaction creation-time window.

<details>
<summary>Lineage table for partner_defined_data_value</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionAttribute` | 1 row / transaction_guid + attribute_nm | attribute_nm | varchar(255) | Attribute key that identifies the value | PartnerDefinedData | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionAttribute.sql#L3); [transactionAttribute.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionAttribute.sql) | [lookup] Selects the meaning of `value_tx` in `raw_import_cache.transactionAttribute`. |
| `raw_import_cache.transactionAttribute` | 1 row / transaction_guid + attribute_nm | value_tx | varchar(512) | Attribute value selected by Attribute_nm | MG005TRW4OP6XX0WLUBA | Backend | [#L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionAttribute.sql#L4); [transactionAttribute.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionAttribute.sql) | [passthrough] Reads `value_tx` for the matching attribute name from `raw_import_cache.transactionAttribute`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | partner_defined_data_value | varchar(255) | Partner-defined data | MG005TRW4OP6XX0WLUBA | Backend | [#L248](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L248) | [passthrough] Reads `PartnerDefinedData` from `raw_import_cache.transactionAttribute`. |
| `public.fact_transaction` | 1 row / transaction_guid | partner_defined_data_value | varchar(255) | Partner-defined transaction data | MG005TRW4OP6XX0WLUBA | Backend | [#L142](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L142) | [passthrough] Copies `partner_defined_data_value` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | partner_defined_data_value | varchar(255) | Partner payload | MG005TRW4OP6XX0WLUBA | Backend | [#L317](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L317) | [passthrough] Copies `partner_defined_data_value` from `public.fact_transaction`. |

</details>

## 108. `partner_channel`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionAttribute`"]
  n1["`raw_import_cache.refund`"]
  n2["`warehouse_loader.fact_transaction_base`"]
  n3["`public.fact_transaction`"]
  n4["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
  n3 --> n4
```

**Notes:** `public.dim_partner_channel` is joined to `warehouse_loader.fact_transaction_base`, where it sets `partner_channel_key`, and to `public.fact_transaction`. The stage uses the transaction Channel attribute when present, otherwise the parent purchase Channel attribute for refunds (no date filter); unmatched values use the empty-channel dimension row. The attribute value is from `raw_import_cache.transactionAttribute.value_tx`. Dimension value column(s): `public.dim_partner_channel.partner_channel_id`. Temporary `#refund_parent_platform_attrs` carries the parent purchase's Channel / PartnerPlatform attributes for refund rows; it is excluded from the permanent flow.

<details>
<summary>Lineage table for partner_channel</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionAttribute` | 1 row / transaction_guid + attribute_nm | value_tx | varchar(512) | Channel attribute value (`LOWER(TRIM(attribute_nm))='channel'`) | angelstudios | Backend | [#L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionAttribute.sql#L4); [transactionAttribute.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionAttribute.sql) | [lookup] Own attribute (Create_dm ±10 min), or the parent purchase's attribute for refunds (no date filter). |
| `raw_import_cache.refund` | 1 row / refund line (Refund_GUID + Transaction_GUID) | Refund_GUID; Transaction_GUID | varchar(36); varchar(36) | Refund → parent purchase mapping | — | Backend | [#L3-L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/refund.sql#L3-L4); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/refund.sql#L18-L20) | [lookup] Maps a refund to its purchase for the attribute fallback. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | partner_channel_id | varchar(256) | Partner channel id of the matched dimension row | angelstudios | Backend | [#L382-L383](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L382-L383) | [lookup] `public.dim_partner_channel` is joined where `LOWER(TRIM(partner_channel_id)) = LOWER(TRIM(COALESCE(own Channel attribute, parent purchase Channel attribute)))`; the parent purchase's attribute comes from temporary `#refund_parent_platform_attrs` (refunds only). This sets `partner_channel_key`; unmatched rows use the `partner_channel_id = ''` row. |
| `public.fact_transaction` | 1 row / transaction_guid | partner_channel_id | varchar(256) | Partner channel id | angelstudios | Backend | [#L366-L367](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L366-L367) | [lookup] `public.dim_partner_channel.partner_channel_id` joined on `partner_channel_key`. The dimension inserts new `TRIM(value_tx)` values of the `channel` attribute. `partner_channel_key` is set in `warehouse_loader.fact_transaction_base` where `LOWER(TRIM(partner_channel_id)) = LOWER(TRIM(COALESCE(own Channel attribute, parent purchase Channel attribute)))`; unmatched rows use the `partner_channel_id = ''` row. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | partner_channel | varchar(256) | Partner channel id | angelstudios | Backend | [#L319](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L319) | [lookup] `dpc.partner_channel_id AS partner_channel` via `ft.partner_channel_key`. `''` when there is no channel. |

</details>

## 109. `partner_display_name`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionAttribute`"]
  n1["`raw_import_cache.refund`"]
  n2["`warehouse_loader.fact_transaction_base`"]
  n3["`public.fact_transaction`"]
  n4["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
  n3 --> n4
```

**Notes:** `public.dim_partner_channel` is joined to `warehouse_loader.fact_transaction_base`, where it sets `partner_channel_key`, and to `public.fact_transaction`. The display name follows the partner-channel ID; refunds can inherit that ID from the parent purchase through `raw_import_cache.refund`. Source value: `raw_import_cache.transactionAttribute.value_tx` for the PartnerDisplayName attribute. Dimension value column(s): `public.dim_partner_channel.partner_display_name`. Temporary `#refund_parent_platform_attrs` carries the parent purchase's Channel / PartnerPlatform attributes for refund rows; it is excluded from the permanent flow.

<details>
<summary>Lineage table for partner_display_name</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionAttribute` | 1 row / transaction_guid + attribute_nm | value_tx | varchar(512) | PartnerDisplayName value on the same transaction as Channel | Angel Studios | Backend | [#L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionAttribute.sql#L4); [transactionAttribute.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionAttribute.sql) | [lookup] Paired with the transaction's `channel` attribute; display attribute Create_dm ±10 min. |
| `raw_import_cache.refund` | 1 row / refund line (Refund_GUID + Transaction_GUID) | Refund_GUID; Transaction_GUID | varchar(36); varchar(36) | Refund → parent purchase mapping | — | Backend | [#L3-L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/refund.sql#L3-L4); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/refund.sql#L18-L20) | [lookup] A refund inherits the parent's channel key, and therefore its display name. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | partner_display_name | varchar(256) | Partner display name of the matched dimension row | Angel Studios | Backend | [#L382-L383](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L382-L383) | [lookup] `public.dim_partner_channel` is joined where `LOWER(TRIM(partner_channel_id)) = LOWER(TRIM(COALESCE(own Channel attribute, parent purchase Channel attribute)))`; the parent purchase's attribute comes from temporary `#refund_parent_platform_attrs` (refunds only). This sets `partner_channel_key`; unmatched rows use the `partner_channel_id = ''` row. |
| `public.fact_transaction` | 1 row / transaction_guid | partner_display_name | varchar(256) | Partner display name | Angel Studios | Backend | [#L366-L367](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L366-L367) | [lookup] `public.dim_partner_channel.partner_display_name` joined on `partner_channel_key`. Set once per channel as `MIN(TRIM(PartnerDisplayName value_tx))` on the same transaction as the channel attribute; later updated only when NULL or `Unknown`. `partner_channel_key` is set in `warehouse_loader.fact_transaction_base` where `LOWER(TRIM(partner_channel_id)) = LOWER(TRIM(COALESCE(own Channel attribute, parent purchase Channel attribute)))`; unmatched rows use the `partner_channel_id = ''` row. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | partner_display_name | varchar(256) | Partner display name | Angel Studios | Backend | [#L320](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L320) | [lookup] `dpc.partner_display_name`. `Unknown` for the no-channel key. |

</details>

## 110. `partner_platform`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionAttribute`"]
  n1["`raw_import_cache.refund`"]
  n2["`warehouse_loader.fact_transaction_base`"]
  n3["`public.fact_transaction`"]
  n4["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
  n3 --> n4
```

**Notes:** `public.dim_partner_platform` is joined to `warehouse_loader.fact_transaction_base`, where it sets `partner_platform_key`, and to `public.fact_transaction`. A transaction's own PartnerPlatform attribute is primary; refunds inherit it from the parent purchase through `raw_import_cache.refund` when absent. Source value: `raw_import_cache.transactionAttribute.value_tx` for the PartnerPlatform attribute; refunds can inherit the parent purchase value. Dimension value column(s): `public.dim_partner_platform.partner_platform_id`. Temporary `#refund_parent_platform_attrs` carries the parent purchase's Channel / PartnerPlatform attributes for refund rows; it is excluded from the permanent flow.

<details>
<summary>Lineage table for partner_platform</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionAttribute` | 1 row / transaction_guid + attribute_nm | value_tx | varchar(512) | PartnerPlatform attribute value (`LOWER(TRIM(attribute_nm))='partnerplatform'`) | WEBVIEW | Backend | [#L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionAttribute.sql#L4); [transactionAttribute.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionAttribute.sql) | [lookup] Own attribute (±10 min), or the parent purchase's for refunds. |
| `raw_import_cache.refund` | 1 row / refund line (Refund_GUID + Transaction_GUID) | Refund_GUID; Transaction_GUID | varchar(36); varchar(36) | Refund → parent purchase mapping | — | Backend | [#L3-L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/refund.sql#L3-L4); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/refund.sql#L18-L20) | [lookup] Maps a refund to its parent purchase for the PartnerPlatform fallback. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | partner_platform_id | varchar(256) | Partner platform id of the matched dimension row | WEBVIEW | Backend | [#L384-L385](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L384-L385) | [lookup] `public.dim_partner_platform` is joined where `LOWER(TRIM(partner_platform_id)) = LOWER(TRIM(COALESCE(own PartnerPlatform attribute, parent purchase PartnerPlatform attribute)))`; the parent purchase's attribute comes from temporary `#refund_parent_platform_attrs` (refunds only). This sets `partner_platform_key`; unmatched rows use the `partner_platform_id = ''` row. |
| `public.fact_transaction` | 1 row / transaction_guid | partner_platform_id | varchar(256) | Partner platform id | WEBVIEW | Backend | [#L368-L369](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L368-L369) | [lookup] `public.dim_partner_platform.partner_platform_id` joined on `partner_platform_key`. The dimension inserts `MIN(TRIM(value_tx))` per `LOWER(TRIM(value_tx))` for the `partnerplatform` attribute. `partner_platform_key` is set in `warehouse_loader.fact_transaction_base` where `LOWER(TRIM(partner_platform_id)) = LOWER(TRIM(COALESCE(own PartnerPlatform attribute, parent purchase PartnerPlatform attribute)))`; unmatched rows use the `partner_platform_id = ''` row. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | partner_platform | varchar(256) | Partner platform id | WEBVIEW | Backend | [#L321](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L321) | [lookup] `dpp.partner_platform_id AS partner_platform`. |

</details>

## 111. `network_token_usage`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionAttribute`"]
  n1["`raw_import_cache.refund`"]
  n2["`warehouse_loader.fact_transaction_base`"]
  n3["`public.fact_transaction`"]
  n4["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
  n3 --> n4
```

**Notes:** `warehouse_loader.fact_transaction_base` uses the transaction's own NetworkToken attribute first; for refunds it falls back to the parent purchase's attribute through `raw_import_cache.refund`. Source value: `raw_import_cache.transactionAttribute.value_tx` for NetworkToken; refund fallback reads the parent purchase value. The ETL helper `#refund_parent_platform_attrs` is temporary and is not part of the permanent flow. Temporary ETL tables excluded from the flow: `#refund_parent_platform_attrs`. Temporary `#refund_parent_platform_attrs` carries parent-purchase platform attributes for refund rows.

<details>
<summary>Lineage table for network_token_usage</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionAttribute` | 1 row / transaction_guid + attribute_nm | attribute_nm | varchar(255) | Attribute key | NetworkToken | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionAttribute.sql#L3); [transactionAttribute.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionAttribute.sql) | [lookup] `LOWER(TRIM(attribute_nm)) = 'networktoken'`. Own: Create_dm ±10 min. Parent: no date filter. |
| `raw_import_cache.transactionAttribute` | 1 row / transaction_guid + attribute_nm | value_tx | varchar(512) | Network-token indicator | true | Backend | [#L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionAttribute.sql#L4); [transactionAttribute.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionAttribute.sql) | [passthrough] Supplies the attribute value. |
| `raw_import_cache.refund` | 1 row / refund line (Refund_GUID + Transaction_GUID) | Refund_GUID; Transaction_GUID | varchar(36); varchar(36) | Refund → parent purchase mapping | — | Backend | [#L3-L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/refund.sql#L3-L4); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/refund.sql#L18-L20) | [lookup] Supplies refund-to-parent-purchase mapping for the partner/platform fallback. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | network_token_usage | boolean | Network-token usage flag | true | Derived | [#L261](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L261) | [conditional] `CASE WHEN LOWER(TRIM(COALESCE(own value, parent value))) = 'true' THEN TRUE ELSE FALSE`. |
| `public.fact_transaction` | 1 row / transaction_guid | network_token_usage | boolean | Whether network-token payment was used | true | Derived | [#L146](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L146) | [passthrough] Copies `network_token_usage` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | network_token_usage | boolean | Network token usage | true | Derived | [#L322](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L322) | [passthrough] Copies `ft.network_token_usage`. |

</details>

## 112. `property_group`

```mermaid
flowchart TB
  n0["`raw_import_cache.transaction`"]
  n1["`raw_import_cache.refund`"]
  n2["`warehouse_loader.fact_transaction_base`"]
  n3["`public.fact_transaction`"]
  n4["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
  n3 --> n4
```

**Notes:** `public.dim_property` is joined to `warehouse_loader.fact_transaction_base`, where it sets `property_key`, and to `public.fact_transaction`, which stores `property_group`. A refund with blank `Property_nm` uses the parent purchase property. Since DE-12108 (merged Nov 25 and Dec 1, 2026), the dimension maps blank or known Fandango aliases to `Fandango US`; rows loaded before that change keep `Fandango USA`. Value column: `public.dim_property.property_group`.

<details>
<summary>Lineage table for property_group</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transaction` | 1 row / transaction_guid | Property_nm | varchar(60) | Selling property name | Fandango | Backend | [#L19](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L19); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] From `tblTransaction.Property_nm`. |
| `raw_import_cache.refund` | 1 row / refund line (Refund_GUID + Transaction_GUID) | Refund_GUID; Transaction_GUID | varchar(36); varchar(36) | Refund → parent purchase mapping | — | Backend | [#L3-L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/refund.sql#L3-L4); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/refund.sql#L18-L20) | [lookup] Lets a refund with blank Property_nm use the parent purchase's Property_nm. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | property_group | varchar(60) | Property group of the matched property | Fandango US | Derived | [#L333-L342](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L333-L342) | [lookup/conditional] `public.dim_property` is joined where `property_id` matches the transaction's `Property_nm`; a refund with blank `Property_nm` uses its parent purchase's `Property_nm` (through `raw_import_cache.refund`), and `Fandango` and `Fandango USA` map to `Fandango US` (since DE-12108). This sets `property_key`; unmatched values use the `property_id = ''` row. |
| `public.fact_transaction` | 1 row / transaction_guid | property_group | varchar(60) | Property group | Fandango US | Derived | [#L133](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L133); [#L169-L170](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L169-L170) | [lookup/conditional] `dp.property_group`, from `public.dim_property` joined on the base row's `property_key`, is stored in `public.fact_transaction`. The dimension sets `property_group` to `Fandango US` (since DE-12108; `Fandango USA` before) when `Property_nm` is NULL or one of '', Fandango, Fandango USA, Flixster, MovieTickets, Undefined; else `TRIM(Property_nm)`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | property_group | varchar(60) | Property group | Fandango US | Derived | [#L305](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L305) | [lookup] `dp.property_group` via `ft.property_key = dp.property_key`. |

</details>

## 113. `is_plf`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionPerformanceAttribute`"]
  n1["`analytics_manual.plf_amenity_mapping`"]
  n2["`warehouse_loader.fact_transaction_base`"]
  n3["`public.fact_transaction`"]
  n4["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
  n3 --> n4
```

**Notes:** `analytics_manual.plf_amenity_mapping` is a manually maintained mapping (no source classification). Temporary `#transaction_amenity_flags` rolls the mapped amenities up to one row per transaction before the base load; it is excluded from the permanent flow.

<details>
<summary>Lineage table for is_plf</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionPerformanceAttribute` | 1 row / transaction_guid + Perf_id | amenity_ids | varchar(100) | Comma-delimited amenity IDs | 3,10 | Backend | [#L9](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionPerformanceAttribute.sql#L9); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionPerformanceAttribute.sql#L19-L21) | [passthrough] From `tblTransaction_PerformanceAttribute.Amenity_ids`. |
| `analytics_manual.plf_amenity_mapping` | 1 row / amenity_id | is_plf | varchar(16) | Manual is_plf flag (`yes`/other; stored lowercase and compared case-insensitively) per amenity | yes |  |  | [lookup] Joined where `amenity_id` matches a whole comma-delimited token (spaces removed). |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | is_plf | boolean | is_plf amenity flag | true | Derived | [#L263](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L263) | [aggregate/conditional] `COALESCE(taf.is_plf, FALSE)`, where temporary `#transaction_amenity_flags` computes `MAX(UPPER(TRIM(pam.is_plf)) = 'YES')` per transaction over TPA rows with non-empty amenity_ids, `performance_dm >= 2017-12-31`, TPA `Create_dm` in [begin−10m, end+1d] and transaction `Create_dm` in the batch. |
| `public.fact_transaction` | 1 row / transaction_guid | is_plf | boolean | Whether the performance has a PLF amenity | true | Derived | [#L148](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L148) | [passthrough] Copies `is_plf` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | is_plf | boolean | PLF amenity flag | true | Derived | [#L323](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L323) | [passthrough] Copies `ft.is_plf`. |

</details>

## 114. `is_imax`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionPerformanceAttribute`"]
  n1["`analytics_manual.plf_amenity_mapping`"]
  n2["`warehouse_loader.fact_transaction_base`"]
  n3["`public.fact_transaction`"]
  n4["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
  n3 --> n4
```

**Notes:** `analytics_manual.plf_amenity_mapping` is a manually maintained mapping (no source classification). Temporary `#transaction_amenity_flags` rolls the mapped amenities up to one row per transaction before the base load; it is excluded from the permanent flow.

<details>
<summary>Lineage table for is_imax</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionPerformanceAttribute` | 1 row / transaction_guid + Perf_id | amenity_ids | varchar(100) | Comma-delimited amenity IDs | 3,10 | Backend | [#L9](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionPerformanceAttribute.sql#L9); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionPerformanceAttribute.sql#L19-L21) | [passthrough] From `tblTransaction_PerformanceAttribute.Amenity_ids`. |
| `analytics_manual.plf_amenity_mapping` | 1 row / amenity_id | is_imax | varchar(16) | Manual is_imax flag (`yes`/other; stored lowercase and compared case-insensitively) per amenity | yes |  |  | [lookup] Joined where `amenity_id` matches a whole comma-delimited token (spaces removed). |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | is_imax | boolean | is_imax amenity flag | true | Derived | [#L264](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L264) | [aggregate/conditional] `COALESCE(taf.is_imax, FALSE)`, where temporary `#transaction_amenity_flags` computes `MAX(UPPER(TRIM(pam.is_imax)) = 'YES')` per transaction over TPA rows with non-empty amenity_ids, `performance_dm >= 2017-12-31`, TPA `Create_dm` in [begin−10m, end+1d] and transaction `Create_dm` in the batch. |
| `public.fact_transaction` | 1 row / transaction_guid | is_imax | boolean | IMAX amenity flag | true | Derived | [#L149](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L149) | [passthrough] Copies `is_imax` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | is_imax | boolean | IMAX amenity flag | true | Derived | [#L324](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L324) | [passthrough] Copies `ft.is_imax`. |

</details>

## 115. `is_3d`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionPerformanceAttribute`"]
  n1["`analytics_manual.plf_amenity_mapping`"]
  n2["`warehouse_loader.fact_transaction_base`"]
  n3["`public.fact_transaction`"]
  n4["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
  n3 --> n4
```

**Notes:** `analytics_manual.plf_amenity_mapping` is a manually maintained mapping (no source classification). Temporary `#transaction_amenity_flags` rolls the mapped amenities up to one row per transaction before the base load; it is excluded from the permanent flow.

<details>
<summary>Lineage table for is_3d</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionPerformanceAttribute` | 1 row / transaction_guid + Perf_id | amenity_ids | varchar(100) | Comma-delimited amenity IDs | 3,10 | Backend | [#L9](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionPerformanceAttribute.sql#L9); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionPerformanceAttribute.sql#L19-L21) | [passthrough] From `tblTransaction_PerformanceAttribute.Amenity_ids`. |
| `analytics_manual.plf_amenity_mapping` | 1 row / amenity_id | is_3d | varchar(16) | Manual is_3d flag (`yes`/other; stored lowercase and compared case-insensitively) per amenity | yes |  |  | [lookup] Joined where `amenity_id` matches a whole comma-delimited token (spaces removed). |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | is_3d | boolean | is_3d amenity flag | true | Derived | [#L265](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L265) | [aggregate/conditional] `COALESCE(taf.is_3d, FALSE)`, where temporary `#transaction_amenity_flags` computes `MAX(UPPER(TRIM(pam.is_3d)) = 'YES')` per transaction over TPA rows with non-empty amenity_ids, `performance_dm >= 2017-12-31`, TPA `Create_dm` in [begin−10m, end+1d] and transaction `Create_dm` in the batch. |
| `public.fact_transaction` | 1 row / transaction_guid | is_3d | boolean | 3D amenity flag | true | Derived | [#L150](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L150) | [passthrough] Copies `is_3d` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | is_3d | boolean | 3D amenity flag | true | Derived | [#L325](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L325) | [passthrough] Copies `ft.is_3d`. |

</details>

## 116. `is_higher_fee_amenity`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionPerformanceAttribute`"]
  n1["`analytics_manual.plf_amenity_mapping`"]
  n2["`warehouse_loader.fact_transaction_base`"]
  n3["`public.fact_transaction`"]
  n4["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
  n3 --> n4
```

**Notes:** `analytics_manual.plf_amenity_mapping` is a manually maintained mapping (no source classification). Temporary `#transaction_amenity_flags` rolls the mapped amenities up to one row per transaction before the base load; it is excluded from the permanent flow.

<details>
<summary>Lineage table for is_higher_fee_amenity</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionPerformanceAttribute` | 1 row / transaction_guid + Perf_id | amenity_ids | varchar(100) | Comma-delimited amenity IDs | 3,10 | Backend | [#L9](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionPerformanceAttribute.sql#L9); [#L19-L21](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionPerformanceAttribute.sql#L19-L21) | [passthrough] From `tblTransaction_PerformanceAttribute.Amenity_ids`. |
| `analytics_manual.plf_amenity_mapping` | 1 row / amenity_id | is_higher_fee_amenity | varchar(16) | Manual is_higher_fee_amenity flag (`yes`/other; stored lowercase and compared case-insensitively) per amenity | yes |  |  | [lookup] Joined where `amenity_id` matches a whole comma-delimited token (spaces removed). |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | is_higher_fee_amenity | boolean | is_higher_fee_amenity amenity flag | true | Derived | [#L266](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L266) | [aggregate/conditional] `COALESCE(taf.is_higher_fee_amenity, FALSE)`, where temporary `#transaction_amenity_flags` computes `MAX(UPPER(TRIM(pam.is_higher_fee_amenity)) = 'YES')` per transaction over TPA rows with non-empty amenity_ids, `performance_dm >= 2017-12-31`, TPA `Create_dm` in [begin−10m, end+1d] and transaction `Create_dm` in the batch. |
| `public.fact_transaction` | 1 row / transaction_guid | is_higher_fee_amenity | boolean | Higher-fee amenity flag | true | Derived | [#L151](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L151) | [passthrough] Copies `is_higher_fee_amenity` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | is_higher_fee_amenity | boolean | higher-fee amenity flag | true | Derived | [#L326](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L326) | [passthrough] Copies `ft.is_higher_fee_amenity`. |

</details>

## 117. `utm_source`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionAttribute`"]
  n1["`warehouse_loader.fact_transaction_base`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

**Notes:** Reads `value_tx` for `UtmSource` from `raw_import_cache.transactionAttribute`. The match uses the attribute row's own `Create_dm`, which must fall in the run window widened by 10 minutes on each side ([begin − 10 min, end + 10 min)); it is not tied to the transaction's `Create_dm`.

<details>
<summary>Lineage table for utm_source</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionAttribute` | 1 row / transaction_guid + attribute_nm | attribute_nm | varchar(255) | Attribute key that identifies the value | UtmSource | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionAttribute.sql#L3); [transactionAttribute.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionAttribute.sql) | [lookup] Selects the meaning of `value_tx` in `raw_import_cache.transactionAttribute`. |
| `raw_import_cache.transactionAttribute` | 1 row / transaction_guid + attribute_nm | value_tx | varchar(512) | Attribute value selected by Attribute_nm | bing | Backend | [#L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionAttribute.sql#L4); [transactionAttribute.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionAttribute.sql) | [passthrough] Reads `value_tx` for the matching attribute name from `raw_import_cache.transactionAttribute`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | utm_source | varchar(255) | UTM source | bing | Backend | [#L269](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L269) | [lookup] Selects `value_tx` where `attribute_nm = 'UtmSource'` (exact, case-sensitive) and the attribute `Create_dm` is in [begin−10 min, end+10 min). |
| `public.fact_transaction` | 1 row / transaction_guid | utm_source | varchar(255) | UTM source associated with the transaction | bing | Backend | [#L154](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L154) | [passthrough] Copies `utm_source` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | utm_source | varchar(255) | UTM source | bing | Backend | [#L338](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L338) | [passthrough] Copies `utm_source` from `public.fact_transaction`. |

</details>

## 118. `utm_medium`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionAttribute`"]
  n1["`warehouse_loader.fact_transaction_base`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

**Notes:** Reads `value_tx` for `UtmMedium` from `raw_import_cache.transactionAttribute`. The match uses the attribute row's own `Create_dm`, which must fall in the run window widened by 10 minutes on each side ([begin − 10 min, end + 10 min)); it is not tied to the transaction's `Create_dm`.

<details>
<summary>Lineage table for utm_medium</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionAttribute` | 1 row / transaction_guid + attribute_nm | attribute_nm | varchar(255) | Attribute key that identifies the value | UtmMedium | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionAttribute.sql#L3); [transactionAttribute.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionAttribute.sql) | [lookup] Selects the meaning of `value_tx` in `raw_import_cache.transactionAttribute`. |
| `raw_import_cache.transactionAttribute` | 1 row / transaction_guid + attribute_nm | value_tx | varchar(512) | Attribute value selected by Attribute_nm | cpc | Backend | [#L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionAttribute.sql#L4); [transactionAttribute.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionAttribute.sql) | [passthrough] Reads `value_tx` for the matching attribute name from `raw_import_cache.transactionAttribute`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | utm_medium | varchar(255) | UTM medium | cpc | Backend | [#L270](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L270) | [lookup] Selects `value_tx` where `attribute_nm = 'UtmMedium'` (exact, case-sensitive) and the attribute `Create_dm` is in [begin−10 min, end+10 min). |
| `public.fact_transaction` | 1 row / transaction_guid | utm_medium | varchar(255) | UTM medium associated with the transaction | cpc | Backend | [#L155](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L155) | [passthrough] Copies `utm_medium` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | utm_medium | varchar(255) | UTM medium | cpc | Backend | [#L339](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L339) | [passthrough] Copies `utm_medium` from `public.fact_transaction`. |

</details>

## 119. `utm_campaign`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionAttribute`"]
  n1["`warehouse_loader.fact_transaction_base`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

**Notes:** Reads `value_tx` for `UtmCampaign` from `raw_import_cache.transactionAttribute`. The match uses the attribute row's own `Create_dm`, which must fall in the run window widened by 10 minutes on each side ([begin − 10 min, end + 10 min)); it is not tied to the transaction's `Create_dm`.

<details>
<summary>Lineage table for utm_campaign</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionAttribute` | 1 row / transaction_guid + attribute_nm | attribute_nm | varchar(255) | Attribute key that identifies the value | UtmCampaign | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionAttribute.sql#L3); [transactionAttribute.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionAttribute.sql) | [lookup] Selects the meaning of `value_tx` in `raw_import_cache.transactionAttribute`. |
| `raw_import_cache.transactionAttribute` | 1 row / transaction_guid + attribute_nm | value_tx | varchar(512) | Attribute value selected by Attribute_nm | PMARK_BAU~… | Backend | [#L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionAttribute.sql#L4); [transactionAttribute.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionAttribute.sql) | [passthrough] Reads `value_tx` for the matching attribute name from `raw_import_cache.transactionAttribute`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | utm_campaign | varchar(255) | UTM campaign | PMARK_BAU~… | Backend | [#L271](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L271) | [lookup] Selects `value_tx` where `attribute_nm = 'UtmCampaign'` (exact, case-sensitive) and the attribute `Create_dm` is in [begin−10 min, end+10 min). |
| `public.fact_transaction` | 1 row / transaction_guid | utm_campaign | varchar(255) | UTM campaign associated with the transaction | PMARK_BAU~… | Backend | [#L156](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L156) | [passthrough] Copies `utm_campaign` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | utm_campaign | varchar(255) | UTM campaign | PMARK_BAU~… | Backend | [#L340](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L340) | [passthrough] Copies `utm_campaign` from `public.fact_transaction`. |

</details>

## 120. `utm_content`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionAttribute`"]
  n1["`warehouse_loader.fact_transaction_base`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

**Notes:** Reads `value_tx` for `UtmContent` from `raw_import_cache.transactionAttribute`. The match uses the attribute row's own `Create_dm`, which must fall in the run window widened by 10 minutes on each side ([begin − 10 min, end + 10 min)); it is not tied to the transaction's `Create_dm`.

<details>
<summary>Lineage table for utm_content</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionAttribute` | 1 row / transaction_guid + attribute_nm | attribute_nm | varchar(255) | Attribute key that identifies the value | UtmContent | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionAttribute.sql#L3); [transactionAttribute.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionAttribute.sql) | [lookup] Selects the meaning of `value_tx` in `raw_import_cache.transactionAttribute`. |
| `raw_import_cache.transactionAttribute` | 1 row / transaction_guid + attribute_nm | value_tx | varchar(512) | Attribute value selected by Attribute_nm | PSP~KW_Brand~… | Backend | [#L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionAttribute.sql#L4); [transactionAttribute.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionAttribute.sql) | [passthrough] Reads `value_tx` for the matching attribute name from `raw_import_cache.transactionAttribute`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | utm_content | varchar(255) | UTM content | PSP~KW_Brand~… | Backend | [#L272](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L272) | [lookup] Selects `value_tx` where `attribute_nm = 'UtmContent'` (exact, case-sensitive) and the attribute `Create_dm` is in [begin−10 min, end+10 min). |
| `public.fact_transaction` | 1 row / transaction_guid | utm_content | varchar(255) | UTM content associated with the transaction | PSP~KW_Brand~… | Backend | [#L157](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L157) | [passthrough] Copies `utm_content` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | utm_content | varchar(255) | UTM content | PSP~KW_Brand~… | Backend | [#L341](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L341) | [passthrough] Copies `utm_content` from `public.fact_transaction`. |

</details>

## 121. `utm_term`

```mermaid
flowchart TB
  n0["`raw_import_cache.transactionAttribute`"]
  n1["`warehouse_loader.fact_transaction_base`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

**Notes:** Reads `value_tx` for `UtmTerm` from `raw_import_cache.transactionAttribute`. The match uses the attribute row's own `Create_dm`, which must fall in the run window widened by 10 minutes on each side ([begin − 10 min, end + 10 min)); it is not tied to the transaction's `Create_dm`.

<details>
<summary>Lineage table for utm_term</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transactionAttribute` | 1 row / transaction_guid + attribute_nm | attribute_nm | varchar(255) | Attribute key that identifies the value | UtmTerm | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionAttribute.sql#L3); [transactionAttribute.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionAttribute.sql) | [lookup] Selects the meaning of `value_tx` in `raw_import_cache.transactionAttribute`. |
| `raw_import_cache.transactionAttribute` | 1 row / transaction_guid + attribute_nm | value_tx | varchar(512) | Attribute value selected by Attribute_nm | fandango movies | Backend | [#L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/transactionAttribute.sql#L4); [transactionAttribute.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/transactionAttribute.sql) | [passthrough] Reads `value_tx` for the matching attribute name from `raw_import_cache.transactionAttribute`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | utm_term | varchar(255) | UTM term | fandango movies | Backend | [#L273](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L273) | [lookup] Selects `value_tx` where `attribute_nm = 'UtmTerm'` (exact, case-sensitive) and the attribute `Create_dm` is in [begin−10 min, end+10 min). |
| `public.fact_transaction` | 1 row / transaction_guid | utm_term | varchar(255) | UTM term associated with the transaction | fandango movies | Backend | [#L158](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L158) | [passthrough] Copies `utm_term` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | utm_term | varchar(255) | UTM term | fandango movies | Backend | [#L342](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L342) | [passthrough] Copies `utm_term` from `public.fact_transaction`. |

</details>

## 122. `ticket_tax_rate`

```mermaid
flowchart TB
  n0["`raw_import_cache.transaction`"]
  n1["`warehouse_loader.fact_transaction_base`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

**Notes:** The ETL is a straight passthrough of `tblTransaction.ticketTaxRate_rt`; nothing in the code sets it to NULL. In production data the value is populated on PR ticket-tax transactions (NULL otherwise), with source data in scope from 2026-09-28.

<details>
<summary>Lineage table for ticket_tax_rate</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transaction` | 1 row / transaction_guid | tickettaxrate_rt | decimal(6,4) | Ticket tax rate | 11.5000 | Backend | [#L23](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L23); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] Reads `tickettaxrate_rt` from `raw_import_cache.transaction`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | ticket_tax_rate | decimal(6,4) | Ticket tax rate | 11.5000 | Backend | [#L267](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L267) | [passthrough] Copies `tickettaxrate_rt` from `raw_import_cache.transaction`. |
| `public.fact_transaction` | 1 row / transaction_guid | ticket_tax_rate | decimal(6,4) | Ticket tax rate associated with the transaction | 11.5000 | Backend | [#L152](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L152) | [passthrough] Copies `ticket_tax_rate` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | ticket_tax_rate | decimal(6,4) | PR ticket tax rate | 11.5000 | Backend | [#L327](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L327) | [passthrough] Copies `ticket_tax_rate` from `public.fact_transaction`. |

</details>

## 123. `is_ticket_tax_transaction`

```mermaid
flowchart TB
  n0["`raw_import_cache.transaction`"]
  n1["`warehouse_loader.fact_transaction_base`"]
  n2["`public.fact_transaction`"]
  n3["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

<details>
<summary>Lineage table for is_ticket_tax_transaction</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `raw_import_cache.transaction` | 1 row / transaction_guid | tickettaxtransaction_bt | boolean | Ticket-tax transaction flag | true | Backend | [#L24](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L24); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] Reads `tickettaxtransaction_bt` from `raw_import_cache.transaction`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | is_ticket_tax_transaction | boolean | Ticket-tax transaction flag | true | Derived | [#L268](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L268) | [conditional] Uses `tickettaxtransaction_bt` from `raw_import_cache.transaction`; NULL defaults to false. |
| `public.fact_transaction` | 1 row / transaction_guid | is_ticket_tax_transaction | boolean | Whether ticket tax applies to the transaction | true | Derived | [#L153](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L153) | [passthrough] Copies `is_ticket_tax_transaction` from `warehouse_loader.fact_transaction_base`. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | is_ticket_tax_transaction | boolean | PR tax txn flag | true | Derived | [#L328](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L328) | [passthrough] Copies `is_ticket_tax_transaction` from `public.fact_transaction`. |

</details>

## 124. `ticket_tax_amount`

```mermaid
flowchart TB
  n0["`data_lake.salestaxtransaction`"]
  n1["`raw_import_cache.stgsalestaxtransaction`"]
  n2["`raw_import_cache.stgsalestaxtransaction_unmatched`"]
  n3["`raw_import_cache.transaction`"]
  n4["`warehouse_loader.fact_transaction_base`"]
  n5["`public.fact_transaction`"]
  n6["`public.fact_sales_fee_tax`"]
  n7["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n1 --> n6
  n2 --> n6
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
```

**Notes:** Temporary `#TICKET_TAX_BASE` (ticket base per transaction, using the parent purchase for refunds), `#NEW_TRANSACTIONS_TICKET` (line item 2, latest load_date per document) and `#transactionSalesTax` (180-day Analytics update) are excluded from the permanent flow. `public.dim_transaction_type` is joined to `public.fact_transaction` on `transaction_type_key`; its `transaction_type_id` decides the Refund/Exchange branch of the tax load. Temporary `#salestax_transaction` and `#salestaxtransaction_parquet` (in `transactions.sql`) build `data_lake.salestaxtransaction` from the Vertex result file; both are excluded from the permanent flow. `warehouse_loader.fact_transaction_base` is shown because `public.dim_transaction_type` is joined to it to set `transaction_type_key`.

<details>
<summary>Lineage table for ticket_tax_amount</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `data_lake.salestaxtransaction` | 1 row / document_number + lineitem_number + load_date | document_number; lineitem_number; total_lineitem_tax; load_date; status | varchar(50); int; numeric(19,4); varchar; varchar(50) | Vertex sales-tax results in the data lake | 0.35 | Third-party | [#L31-L64](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions.sql#L31-L64) | [conditional] The Vertex result file is copied into a temporary table; rows with a blank `error_text` are unloaded as Parquet to the data-lake path that this external table reads, with `load_date` set to the load time. |
| `raw_import_cache.stgsalestaxtransaction` | 1 row / document_number + lineitem_number + load_date | total_lineitem_tax | numeric(19,4) | Staged Vertex tax rows | 1.65 | Third-party | [transactions_load.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql) | [conditional] Loaded from `data_lake.salestaxtransaction` (Vertex results) where `status='OK'`, `document_number` not like `%_con`/`%_tkt`, `load_date > last watermark`. `document_number` is upper-cased. |
| `raw_import_cache.stgsalestaxtransaction_unmatched` | 1 row / document_number + lineitem_number + load_date | total_lineitem_tax | numeric(19,4) | Earlier Vertex rows that had no matching fact_transaction yet; retried each run | 1.65 | Third-party | [#L198](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L198) | [conditional] Unioned with stg, excluding `%_CON`/`%_TKT`. Rows are deleted once matched. Rows staged in `raw_import_cache.stgsalestaxtransaction` that find no matching transaction are inserted here. |
| `raw_import_cache.transaction` | 1 row / transaction_guid | transaction_guid; Transaction_tp | char(37); varchar(40) | Transaction id and type | —; POSS-Vista Ticket Purchase | Backend | [#L2-L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L2-L3); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] From MSSQL `tblTransaction`; `Transaction_tp` is the raw value behind `public.fact_transaction.transaction_type_key` (set in the base load), which joins `dim_transaction_type`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_guid; transaction_type_id | varchar(36); varchar(40) | Transaction id; transaction type of the matched dimension row | —; POSS-Vista Ticket Purchase | Backend | [#L318-L319](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L318-L319) | [lookup] `transaction_guid` passes through from `raw_import_cache.transaction`. `public.dim_transaction_type` is joined where `transaction_type_id = Transaction_tp`, which sets `transaction_type_key`; unmatched rows use the `transaction_type_id = ''` row. The base table supplies the rows loaded into `public.fact_transaction`. |
| `public.fact_transaction` | 1 row / transaction_guid | transaction_guid; transaction_type_id; ticket_sales_amount | varchar(36); varchar(40); numeric(19,4) | Transaction matched to the Vertex document; its transaction type; ticket base (from the item aggregate, see 079) | —; POSS-Vista Ticket Purchase; 16.00 | ETL | [#L64-L65](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L64-L65) | [lookup/conditional] INNER JOIN on `document_number = fact_transaction.transaction_guid` (`document_number` is upper-cased when staged). `ticket_base = COALESCE(parent purchase ticket_sales_amount (refunds, via public.fact_return), own ticket_sales_amount)` must be non-null and not 0. `public.dim_transaction_type.transaction_type_id`, joined on `transaction_type_key`, decides the Refund/Exchange branch. |
| `public.fact_sales_fee_tax` | 1 row / transaction_guid | pr_ticket_tax_amount | numeric(19,4) | PR ticket tax for purchases | 1.65 | Third-party/Derived | [#L463-L469](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L463-L469) | [conditional] Line item 2 is matched to the transaction; `ticket_base` (own or parent-purchase ticket_sales_amount) must be non-null and ≠ 0, and the latest load_date per document and line is used. UPDATEs an existing `fact_sales_fee_tax` row created from line item 1: `pr_ticket_tax_amount = total_lineitem_tax` for non-Refund/Exchange rows, and `is_pr_transaction = 1` on every matched row. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | ticket_tax_amount | numeric(19,4) | Vertex ticket tax amount (PR only; in scope from 2026-09-28) | 1.65 | Third-party/Derived | [#L336](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L336); [#L614-L628](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L614-L628) | [rename/cast] `fstax.pr_ticket_tax_amount` → `ticket_tax_amount` in the half-hourly INSERT (LEFT JOIN on transaction_guid). The salestax UPDATE re-applies it for the last 180 days (`transaction_date_lag`). NULL for non-PR rows and refunds. |

</details>

## 125. `pre_tax_ticket_sales_amount`

```mermaid
flowchart TB
  n0["`data_lake.salestaxtransaction`"]
  n1["`raw_import_cache.transactionItem`"]
  n2["`raw_import_cache.stgsalestaxtransaction`"]
  n3["`raw_import_cache.stgsalestaxtransaction_unmatched`"]
  n4["`raw_import_cache.transaction`"]
  n5["`public.fact_transaction_item`"]
  n6["`warehouse_loader.fact_transaction_base`"]
  n7["`warehouse_loader.fact_transaction_item_aggregate`"]
  n8["`public.fact_transaction`"]
  n9["`public.fact_sales_fee_tax`"]
  n10["`analytics.transactions_data_source`"]
  n0 --> n2
  n1 --> n5
  n2 --> n3
  n2 --> n9
  n3 --> n9
  n4 --> n6
  n5 --> n7
  n6 --> n8
  n7 --> n8
  n8 --> n9
  n8 --> n10
  n9 --> n10
```

**Notes:** Temporary `#TICKET_TAX_BASE` (ticket base per transaction, using the parent purchase for refunds), `#NEW_TRANSACTIONS_TICKET` (line item 2, latest load_date per document) and `#transactionSalesTax` (180-day Analytics update) are excluded from the permanent flow. `#transaction_item_aggregate` (item totals) is also temporary. `warehouse_loader.fact_transaction_base` is shown because `public.dim_transaction_type`, joined on its `transaction_type_key`, decides whether the item aggregate is joined (refund rows get NULL). Analytics reads `public.fact_transaction.ticket_sales_amount` directly and subtracts the Vertex ticket tax. Temporary `#salestax_transaction` and `#salestaxtransaction_parquet` (in `transactions.sql`) build `data_lake.salestaxtransaction` from the Vertex result file; both are excluded from the permanent flow.

<details>
<summary>Lineage table for pre_tax_ticket_sales_amount</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `data_lake.salestaxtransaction` | 1 row / document_number + lineitem_number + load_date | document_number; lineitem_number; total_lineitem_tax; load_date; status | varchar(50); int; numeric(19,4); varchar; varchar(50) | Vertex sales-tax results in the data lake | 0.35 | Third-party | [#L31-L64](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions.sql#L31-L64) | [conditional] The Vertex result file is copied into a temporary table; rows with a blank `error_text` are unloaded as Parquet to the data-lake path that this external table reads, with `load_date` set to the load time. |
| `raw_import_cache.transactionItem` | 1 row / transaction_guid + item_guid | Item_qy | integer | Item quantity | 2 | Backend | [#L6](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L6); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L16-L18) | [passthrough] From MSSQL `tblTransaction_Item` joined to `tblTransaction`; half-hourly window on the transaction `create_dm`. |
| `raw_import_cache.transactionItem` | 1 row / transaction_guid + item_guid | Item_at | numeric(10,4) | Item price | 8.00 | Backend | [#L7](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L7); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transactionItem.sql#L16-L18) | [passthrough] From MSSQL `tblTransaction_Item` joined to `tblTransaction`; half-hourly window on the transaction `create_dm`. |
| `raw_import_cache.stgsalestaxtransaction` | 1 row / document_number + lineitem_number + load_date | total_lineitem_tax | numeric(19,4) | Vertex line-item tax | 1.65 | Third-party | [transactions_load.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql) | [conditional] Line item 2 only (see 124); staged from `data_lake.salestaxtransaction`. |
| `raw_import_cache.stgsalestaxtransaction_unmatched` | 1 row / document_number + lineitem_number + load_date | total_lineitem_tax | numeric(19,4) | Unmatched Vertex rows, retried each run | 1.65 | Third-party | [#L198](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L198) | [conditional] Earlier staged rows with no matching `public.fact_transaction`; unioned with the stage (excluding `%_CON`/`%_TKT`), retried each run and deleted once matched. Rows staged in `raw_import_cache.stgsalestaxtransaction` that find no matching transaction are inserted here. |
| `raw_import_cache.transaction` | 1 row / transaction_guid | Transaction_tp | varchar(40) | Transaction type | POSS-Vista Ticket Purchase | Backend | [#L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L3); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] MSSQL `tblTransaction.Transaction_tp`; selects the transaction type key in the base load. |
| `public.fact_transaction_item` | 1 row / transaction_guid + item_guid | item_count | integer | Item quantity | 2 | Backend | [#L87](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionItem.sql#L87) | [passthrough] `ti.Item_qy`. |
| `public.fact_transaction_item` | 1 row / transaction_guid + item_guid | item_amount | numeric(19,4) | Item price | 8.00 | Backend | [#L88](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionItem.sql#L88) | [passthrough] `ti.Item_at`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_type_id | varchar(40) | Transaction type used to gate the item aggregate | POSS-Vista Ticket Purchase | Backend | [#L160-L161](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L160-L161) | [lookup/conditional] `public.dim_transaction_type.transaction_type_id` joined on the base row's `transaction_type_key` in `factTransaction.sql`; `warehouse_loader.fact_transaction_item_aggregate` is joined only when it is not `'Refund'`, so refund rows get NULL. The base table also supplies the rows loaded into `public.fact_transaction`. |
| `warehouse_loader.fact_transaction_item_aggregate` | 1 row / transaction_guid | item_sales_amount | numeric(19,4) | Ticket sales amount | 16.00 | Derived | [#L32](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/factTransactionItemAggregate.sql#L32) | [aggregate] `SUM(item_count * item_amount)` over non-Donation items. |
| `public.fact_transaction` | 1 row / transaction_guid | ticket_sales_amount | numeric(19,4) | Ticket sales amount | 16.00 | Derived | [#L130](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransaction.sql#L130) | [lookup] `ftia.item_sales_amount`. NULL when the item aggregate is not joined (Refund rows) or has no row for the transaction. |
| `public.fact_sales_fee_tax` | 1 row / transaction_guid | pr_ticket_tax_amount | numeric(19,4) | PR ticket tax | 1.65 | Third-party/Derived | [#L463-L469](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L463-L469) | [conditional] See 124. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | pre_tax_ticket_sales_amount | numeric(19,4) | Ticket sales before PR ticket tax | 14.35 | Derived | [#L337](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L337); [#L614-L628](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L614-L628) | [derived] INSERT: `ft.ticket_sales_amount - COALESCE(fstax.pr_ticket_tax_amount, 0)`. salestax UPDATE: `transactions_data_source.ticket_sales_amount - COALESCE(s.pr_ticket_tax_amount, 0)` (180 days). Equals ticket_sales_amount for non-PR rows. NULL whenever `ticket_sales_amount` is NULL: refunds, and purchases with no item-aggregate row (for example, some POSS-Vista purchases). Example from prd 2026-11-08: 16.00 − 1.65 = 14.35. |

</details>

## 126. `returned_ticket_tax_amount`

```mermaid
flowchart TB
  n0["`data_lake.salestaxtransaction`"]
  n1["`raw_import_cache.stgsalestaxtransaction`"]
  n2["`raw_import_cache.stgsalestaxtransaction_unmatched`"]
  n3["`raw_import_cache.transaction`"]
  n4["`raw_import_cache.refund`"]
  n5["`warehouse_loader.fact_transaction_base`"]
  n6["`public.fact_transaction`"]
  n7["`public.fact_sales_fee_tax (refund row)`"]
  n8["`public.fact_return`"]
  n9["`public.fact_sales_fee_tax (purchase row)`"]
  n10["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n1 --> n7
  n2 --> n7
  n3 --> n5
  n4 --> n8
  n5 --> n6
  n6 --> n7
  n7 --> n9
  n8 --> n9
  n9 --> n10
```

**Notes:** No nonzero production examples were found in the audit snapshot; the sign follows the negative-sum rule. Temporary `#TICKET_TAX_BASE` (ticket base per transaction, using the parent purchase for refunds), `#NEW_TRANSACTIONS_TICKET` (line item 2, latest load_date per document) and `#transactionSalesTax` (180-day Analytics update) are excluded from the permanent flow. `public.dim_transaction_type` is joined to `public.fact_transaction` on `transaction_type_key`; its `transaction_type_id` decides the Refund/Exchange branch of the tax load. Temporary `#salestax_transaction` and `#salestaxtransaction_parquet` (in `transactions.sql`) build `data_lake.salestaxtransaction` from the Vertex result file; both are excluded from the permanent flow. `warehouse_loader.fact_transaction_base` is shown because `public.dim_transaction_type` is joined to it to set `transaction_type_key`.

<details>
<summary>Lineage table for returned_ticket_tax_amount</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `data_lake.salestaxtransaction` | 1 row / document_number + lineitem_number + load_date | document_number; lineitem_number; total_lineitem_tax; load_date; status | varchar(50); int; numeric(19,4); varchar; varchar(50) | Vertex sales-tax results in the data lake | 0.35 | Third-party | [#L31-L64](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions.sql#L31-L64) | [conditional] The Vertex result file is copied into a temporary table; rows with a blank `error_text` are unloaded as Parquet to the data-lake path that this external table reads, with `load_date` set to the load time. |
| `raw_import_cache.stgsalestaxtransaction` | 1 row / document_number + lineitem_number + load_date | total_lineitem_tax | numeric(19,4) | Vertex line-item tax on the refund document | 0.0000 | Third-party | [transactions_load.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql) | [conditional] Line item 2 on Refund/Exchange documents. |
| `raw_import_cache.stgsalestaxtransaction_unmatched` | 1 row / document_number + lineitem_number + load_date | total_lineitem_tax | numeric(19,4) | Unmatched Vertex rows, retried each run | 0.0000 | Third-party | [#L198](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L198) | [conditional] Earlier staged rows with no matching `public.fact_transaction`; unioned with the stage (excluding `%_CON`/`%_TKT`), retried each run and deleted once matched. Rows staged in `raw_import_cache.stgsalestaxtransaction` that find no matching transaction are inserted here. |
| `raw_import_cache.transaction` | 1 row / transaction_guid | transaction_guid; Transaction_tp | char(37); varchar(40) | Transaction id and type | —; POSS-Vista Ticket Purchase | Backend | [#L2-L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L2-L3); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] From MSSQL `tblTransaction`; `Transaction_tp` is the raw value behind `public.fact_transaction.transaction_type_key` (set in the base load), which joins `dim_transaction_type`. |
| `raw_import_cache.refund` | 1 row / refund line (Refund_GUID + Transaction_GUID) | Refund_GUID; Transaction_GUID | varchar(36); varchar(36) | Refund → purchase mapping | — | Backend | [#L3-L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/refund.sql#L3-L4); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/refund.sql#L18-L20) | [lookup] From MSSQL `tblRefund`; supplies the refund-to-purchase mapping grouped into `public.fact_return`. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_guid; transaction_type_id | varchar(36); varchar(40) | Transaction id; transaction type of the matched dimension row | —; POSS-Vista Ticket Purchase | Backend | [#L318-L319](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L318-L319) | [lookup] `transaction_guid` passes through from `raw_import_cache.transaction`. `public.dim_transaction_type` is joined where `transaction_type_id = Transaction_tp`, which sets `transaction_type_key`; unmatched rows use the `transaction_type_id = ''` row. The base table supplies the rows loaded into `public.fact_transaction`. |
| `public.fact_transaction` | 1 row / transaction_guid | transaction_guid; transaction_type_id; ticket_sales_amount | varchar(36); varchar(40); numeric(19,4) | Transaction matched to the Vertex document; its transaction type; ticket base (from the item aggregate, see 079) | —; POSS-Vista Ticket Purchase; 16.00 | ETL | [#L64-L65](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L64-L65) | [lookup/conditional] INNER JOIN on `document_number = fact_transaction.transaction_guid` (`document_number` is upper-cased when staged). `ticket_base = COALESCE(parent purchase ticket_sales_amount (refunds, via public.fact_return), own ticket_sales_amount)` must be non-null and not 0. `public.dim_transaction_type.transaction_type_id`, joined on `transaction_type_key`, decides the Refund/Exchange branch. |
| `public.fact_sales_fee_tax` | 1 row / transaction_guid | ticket_tax_return_amount | numeric(19,4) | PR ticket tax on the refund | 0.0000 | Third-party/Derived | [#L463-L469](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L463-L469) | [conditional] See 127. |
| `public.fact_return` | 1 row / return_transaction_guid + purchase_transaction_guid + return_start_datetime + return_reason_code | return_transaction_guid; purchase_transaction_guid | varchar; varchar | Refund → purchase mapping | — | ETL | [#L109-L110](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factReturn.sql#L109-L110) | [lookup] Join `fst.transaction_guid = UPPER(return_transaction_guid)`. |
| `public.fact_sales_fee_tax` | 1 row / transaction_guid | returned_ticket_tax_amount | numeric(19,4) | Ticket tax returned against this purchase | 0.0000 | Derived | [#L555-L577](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L555-L577) | [aggregate] `CASE WHEN COUNT(ticket_tax_return_amount) > 0 THEN -SUM(NVL(ticket_tax_return_amount,0)) ELSE NULL END` grouped by purchase guid. Only updates fst rows with transaction_end_datetime in the last 180 days. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | returned_ticket_tax_amount | numeric(19,4) | Returned ticket tax amount (purchase row) | 0.0000 | Derived | [#L333](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L333); [#L614-L628](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L614-L628) | [passthrough] Half-hourly INSERT from `fstax`, plus the salestax UPDATE (180 days). |

</details>

## 127. `ticket_tax_return_amount`

```mermaid
flowchart TB
  n0["`data_lake.salestaxtransaction`"]
  n1["`raw_import_cache.stgsalestaxtransaction`"]
  n2["`raw_import_cache.stgsalestaxtransaction_unmatched`"]
  n3["`raw_import_cache.transaction`"]
  n4["`raw_import_cache.refund`"]
  n5["`public.fact_return`"]
  n6["`warehouse_loader.fact_transaction_base`"]
  n7["`public.fact_transaction`"]
  n8["`public.fact_sales_fee_tax`"]
  n9["`analytics.transactions_data_source`"]
  n0 --> n1
  n1 --> n2
  n1 --> n8
  n2 --> n8
  n3 --> n6
  n4 --> n5
  n5 --> n8
  n6 --> n7
  n7 --> n8
  n8 --> n9
```

**Notes:** Temporary `#TICKET_TAX_BASE` (ticket base per transaction, using the parent purchase for refunds), `#NEW_TRANSACTIONS_TICKET` (line item 2, latest load_date per document) and `#transactionSalesTax` (180-day Analytics update) are excluded from the permanent flow. `#TICKET_TAX_BASE` matches refunds to purchases through `public.fact_return` and uses `COALESCE(purchase.ticket_sales_amount, own ticket_sales_amount)`. `public.dim_transaction_type` is joined to `public.fact_transaction` on `transaction_type_key`; its `transaction_type_id` decides the Refund/Exchange branch of the tax load. Temporary `#salestax_transaction` and `#salestaxtransaction_parquet` (in `transactions.sql`) build `data_lake.salestaxtransaction` from the Vertex result file; both are excluded from the permanent flow. `warehouse_loader.fact_transaction_base` is shown because `public.dim_transaction_type` is joined to it to set `transaction_type_key`.

<details>
<summary>Lineage table for ticket_tax_return_amount</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `data_lake.salestaxtransaction` | 1 row / document_number + lineitem_number + load_date | document_number; lineitem_number; total_lineitem_tax; load_date; status | varchar(50); int; numeric(19,4); varchar; varchar(50) | Vertex sales-tax results in the data lake | 0.35 | Third-party | [#L31-L64](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions.sql#L31-L64) | [conditional] The Vertex result file is copied into a temporary table; rows with a blank `error_text` are unloaded as Parquet to the data-lake path that this external table reads, with `load_date` set to the load time. |
| `raw_import_cache.stgsalestaxtransaction` | 1 row / document_number + lineitem_number + load_date | total_lineitem_tax | numeric(19,4) | Staged Vertex tax rows | 0.0000 | Third-party | [transactions_load.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql) | [conditional] Staged from `data_lake.salestaxtransaction`; filters as in 124. |
| `raw_import_cache.stgsalestaxtransaction_unmatched` | 1 row / document_number + lineitem_number + load_date | total_lineitem_tax | numeric(19,4) | Unmatched Vertex rows, retried each run | 0.0000 | Third-party | [#L198](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L198) | [conditional] Excludes `%_CON`/`%_TKT`. Rows staged in `raw_import_cache.stgsalestaxtransaction` that find no matching transaction are inserted here. |
| `raw_import_cache.transaction` | 1 row / transaction_guid | transaction_guid; Transaction_tp | char(37); varchar(40) | Transaction id and type | —; POSS-Vista Ticket Purchase | Backend | [#L2-L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L2-L3); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] From MSSQL `tblTransaction`; `Transaction_tp` is the raw value behind `public.fact_transaction.transaction_type_key` (set in the base load), which joins `dim_transaction_type`. |
| `raw_import_cache.refund` | 1 row / refund line (Refund_GUID + Transaction_GUID) | Refund_GUID; Transaction_GUID | varchar(36); varchar(36) | Refund → purchase mapping | — | Backend | [#L3-L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/refund.sql#L3-L4); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/refund.sql#L18-L20) | [lookup] From MSSQL `tblRefund`; supplies the refund-to-purchase mapping grouped into `public.fact_return`. |
| `public.fact_return` | 1 row / return_transaction_guid + purchase_transaction_guid + return_start_datetime + return_reason_code | purchase_transaction_guid | varchar | Refund → purchase mapping, used for ticket_base | — | ETL | [#L110](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factReturn.sql#L110) | [lookup] `ticket_base = COALESCE(purchase.ticket_sales_amount, own)`, because refund rows have NULL ticket_sales_amount. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_guid; transaction_type_id | varchar(36); varchar(40) | Transaction id; transaction type of the matched dimension row | —; POSS-Vista Ticket Purchase | Backend | [#L318-L319](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L318-L319) | [lookup] `transaction_guid` passes through from `raw_import_cache.transaction`. `public.dim_transaction_type` is joined where `transaction_type_id = Transaction_tp`, which sets `transaction_type_key`; unmatched rows use the `transaction_type_id = ''` row. The base table supplies the rows loaded into `public.fact_transaction`. |
| `public.fact_transaction` | 1 row / transaction_guid | transaction_guid; transaction_type_id; ticket_sales_amount | varchar(36); varchar(40); numeric(19,4) | Transaction matched to the Vertex document; its transaction type; ticket base (from the item aggregate, see 079) | —; POSS-Vista Ticket Purchase; 16.00 | ETL | [#L64-L65](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L64-L65) | [lookup/conditional] INNER JOIN on `document_number = fact_transaction.transaction_guid` (`document_number` is upper-cased when staged). `ticket_base = COALESCE(parent purchase ticket_sales_amount (refunds, via public.fact_return), own ticket_sales_amount)` must be non-null and not 0. `public.dim_transaction_type.transaction_type_id`, joined on `transaction_type_key`, decides the Refund/Exchange branch. |
| `public.fact_sales_fee_tax` | 1 row / transaction_guid | ticket_tax_return_amount | numeric(19,4) | PR ticket tax on Refund/Exchange rows | 0.0000 | Third-party/Derived | [#L463-L469](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L463-L469) | [conditional] Line item 2, `ticket_base` non-null and ≠ 0. UPDATE existing fst row: `ticket_tax_return_amount = total_lineitem_tax` when `transaction_type_id IN ('Refund','Exchange')`. Not negated (sign as delivered by Vertex). |
| `analytics.transactions_data_source` | 1 row / transaction_guid | ticket_tax_return_amount | numeric(19,4) | Ticket tax return amount (refund row) | 0.0000 | Third-party/Derived | [#L334](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L334); [#L614-L628](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L614-L628) | [passthrough] INSERT from fstax, plus the salestax UPDATE (180 days). In scope from 2026-09-28. |

</details>

## 128. `ticket_tax_amount_for_returned_purchase`

```mermaid
flowchart TB
  n0["`data_lake.salestaxtransaction`"]
  n1["`raw_import_cache.transaction`"]
  n2["`raw_import_cache.refund`"]
  n3["`raw_import_cache.stgsalestaxtransaction`"]
  n4["`raw_import_cache.stgsalestaxtransaction_unmatched`"]
  n5["`warehouse_loader.fact_transaction_base`"]
  n6["`public.fact_transaction`"]
  n7["`public.fact_sales_fee_tax (purchase row)`"]
  n8["`public.fact_return`"]
  n9["`public.fact_sales_fee_tax (refund row)`"]
  n10["`analytics.transactions_data_source`"]
  n0 --> n3
  n1 --> n5
  n2 --> n8
  n3 --> n4
  n3 --> n7
  n4 --> n7
  n5 --> n6
  n6 --> n7
  n7 --> n9
  n8 --> n9
  n9 --> n10
```

**Notes:** This refund field copies the original purchase tax through `public.fact_return`. Temporary `#TICKET_TAX_BASE` (ticket base per transaction, using the parent purchase for refunds), `#NEW_TRANSACTIONS_TICKET` (line item 2, latest load_date per document) and `#transactionSalesTax` (180-day Analytics update) are excluded from the permanent flow. `public.dim_transaction_type` is joined to `public.fact_transaction` on `transaction_type_key`; its `transaction_type_id` decides the Refund/Exchange branch of the tax load. Temporary `#salestax_transaction` and `#salestaxtransaction_parquet` (in `transactions.sql`) build `data_lake.salestaxtransaction` from the Vertex result file; both are excluded from the permanent flow. `warehouse_loader.fact_transaction_base` is shown because `public.dim_transaction_type` is joined to it to set `transaction_type_key`.

<details>
<summary>Lineage table for ticket_tax_amount_for_returned_purchase</summary>

| Redshift Table | Table Grain | Column Name | Data Type | Description | Example Value | Source | GitHub Link | Logic Explanation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `data_lake.salestaxtransaction` | 1 row / document_number + lineitem_number + load_date | document_number; lineitem_number; total_lineitem_tax; load_date; status | varchar(50); int; numeric(19,4); varchar; varchar(50) | Vertex sales-tax results in the data lake | 0.35 | Third-party | [#L31-L64](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions.sql#L31-L64) | [conditional] The Vertex result file is copied into a temporary table; rows with a blank `error_text` are unloaded as Parquet to the data-lake path that this external table reads, with `load_date` set to the load time. |
| `raw_import_cache.transaction` | 1 row / transaction_guid | transaction_guid; Transaction_tp | char(37); varchar(40) | Transaction id and type | —; POSS-Vista Ticket Purchase | Backend | [#L2-L3](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/extractTicketingTables/warehouse_raw_import_cache_transaction.sql#L2-L3); [#L16-L18](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_half_hourly/sql/copyTicketingTables/warehouse_raw_import_cache_transaction.sql#L16-L18) | [passthrough] From MSSQL `tblTransaction`; `Transaction_tp` is the raw value behind `public.fact_transaction.transaction_type_key` (set in the base load), which joins `dim_transaction_type`. |
| `raw_import_cache.refund` | 1 row / refund line (Refund_GUID + Transaction_GUID) | Refund_GUID; Transaction_GUID | varchar(36); varchar(36) | Refund → purchase mapping | — | Backend | [#L3-L4](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/extractTicketingTables/refund.sql#L3-L4); [#L18-L20](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/warehouse_ticketing_hourly/sql/copyTicketingTables/refund.sql#L18-L20) | [lookup] From MSSQL `tblRefund`; supplies the refund-to-purchase mapping grouped into `public.fact_return`. |
| `raw_import_cache.stgsalestaxtransaction` | 1 row / document_number + lineitem_number + load_date | total_lineitem_tax | numeric(19,4) | Staged Vertex tax rows | 1.65 | Third-party | [transactions_load.sql](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql) | [conditional] Loaded from `data_lake.salestaxtransaction` (Vertex results) where `status='OK'`, `document_number` not like `%_con`/`%_tkt`, `load_date > last watermark`; line item 2 feeds the purchase row's `pr_ticket_tax_amount` (see 124). |
| `raw_import_cache.stgsalestaxtransaction_unmatched` | 1 row / document_number + lineitem_number + load_date | total_lineitem_tax | numeric(19,4) | Unmatched Vertex rows, retried each run | 1.65 | Third-party | [#L198](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L198) | [conditional] Earlier staged rows with no matching `public.fact_transaction`; unioned with the stage (excluding `%_CON`/`%_TKT`), retried each run and deleted once matched. Rows staged in `raw_import_cache.stgsalestaxtransaction` that find no matching transaction are inserted here. |
| `warehouse_loader.fact_transaction_base` | 1 row / transaction_guid | transaction_guid; transaction_type_id | varchar(36); varchar(40) | Transaction id; transaction type of the matched dimension row | —; POSS-Vista Ticket Purchase | Backend | [#L318-L319](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factTransactionBase.sql#L318-L319) | [lookup] `transaction_guid` passes through from `raw_import_cache.transaction`. `public.dim_transaction_type` is joined where `transaction_type_id = Transaction_tp`, which sets `transaction_type_key`; unmatched rows use the `transaction_type_id = ''` row. The base table supplies the rows loaded into `public.fact_transaction`. |
| `public.fact_transaction` | 1 row / transaction_guid | transaction_guid; transaction_type_id; ticket_sales_amount | varchar(36); varchar(40); numeric(19,4) | Transaction matched to the Vertex document; its transaction type; ticket base (from the item aggregate, see 079) | —; POSS-Vista Ticket Purchase; 16.00 | ETL | [#L64-L65](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L64-L65) | [lookup/conditional] INNER JOIN on `document_number = fact_transaction.transaction_guid` (`document_number` is upper-cased when staged). `ticket_base = COALESCE(parent purchase ticket_sales_amount (refunds, via public.fact_return), own ticket_sales_amount)` must be non-null and not 0. `public.dim_transaction_type.transaction_type_id`, joined on `transaction_type_key`, decides the Refund/Exchange branch. |
| `public.fact_sales_fee_tax` | 1 row / transaction_guid | pr_ticket_tax_amount | numeric(19,4) | PR ticket tax on the original purchase | 1.65 | Third-party/Derived | [#L463-L469](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L463-L469) | [conditional] See 124 (Vertex line item 2). |
| `public.fact_return` | 1 row / return_transaction_guid + purchase_transaction_guid + return_start_datetime + return_reason_code | return_transaction_guid; purchase_transaction_guid | varchar; varchar | Refund → purchase mapping | — | ETL | [#L109-L110](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_2_facts/factReturn.sql#L109-L110) | [lookup] Join `fst.transaction_guid = UPPER(purchase_transaction_guid)`. |
| `public.fact_sales_fee_tax` | 1 row / transaction_guid | ticket_tax_amount_for_returned_purchase | numeric(19,4) | Purchase's ticket tax, carried onto the refund | 1.65 | Derived | [#L578-L595](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L578-L595) | [lookup] UPDATE refund row `= purchase fst.pr_ticket_tax_amount`, matched on `UPPER(return_transaction_guid)`. Only rows in the last 180 days. |
| `analytics.transactions_data_source` | 1 row / transaction_guid | ticket_tax_amount_for_returned_purchase | numeric(19,4) | Ticket tax amount for returned purchase | 1.65 | Derived | [#L335](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/ticketing_transformation_half_hourly/sql/tier_4_analytics_and_reports/analyticsTransactionsDataSource.sql#L335); [#L614-L628](https://github.com/fandango/dataeng_datawarehouse/blob/master/dags/ticketing/salestax/sql/transactions_load.sql#L614-L628) | [passthrough] INSERT from fstax, plus the salestax UPDATE. |

</details>


---

Coverage: **128 fields**. The field names and ordinal sequence come from the reordered workbook.
