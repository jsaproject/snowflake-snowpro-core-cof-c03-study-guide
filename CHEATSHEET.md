# Snowflake SnowPro Core (COF-C03) cheatsheet

Fast reference for table types, caching layers, system roles, stages, and performance tuning on `COF-C03`.

## 1. Table types, Time Travel, and Fail-safe

| Table type | Persistence | Time Travel (Standard / Enterprise+) | Fail-safe |
| :--- | :--- | :---: | :---: |
| Permanent (default) | Until explicitly dropped | 0-1 day / 0-90 days | 7 days |
| Transient | Until explicitly dropped | 0-1 day / 0-1 day | 0 days |
| Temporary | Current session only | 0-1 day / 0-1 day | 0 days |
| External table | Metadata over external cloud storage | N/A | N/A |

## 2. Caching layers

| Cache | Layer | Lifetime | Survives warehouse suspend? |
| :--- | :--- | :--- | :---: |
| Metadata cache | Cloud Services | Automatic (always current) | Yes (`MIN`/`MAX`/`COUNT(*)` without warehouse) |
| Query Result cache | Cloud Services | 24 hours (reset on reuse, up to 31 days) | Yes (zero compute cost if exact SQL + unchanged data) |
| Local Disk (Warehouse) cache | Virtual Warehouse SSD | Until warehouse suspends or LRU eviction | No |

## 3. System-defined RBAC roles

- `ORGADMIN`: manages accounts and organization-level usage/replication.
- `ACCOUNTADMIN`: combines `SECURITYADMIN` and `SYSADMIN`; top account role (avoid daily object creation with it; require MFA).
- `SECURITYADMIN`: manages grants globally (`MANAGE GRANTS`) and inherits `USERADMIN`.
- `USERADMIN`: creates and manages users and roles (`CREATE USER`, `CREATE ROLE`).
- `SYSADMIN`: creates warehouses, databases, and objects; custom roles should roll up to `SYSADMIN`.
- `PUBLIC`: automatically granted to every user and role.

## 4. Internal stages quick reference

| Stage type | Syntax | Scope | Can be altered/dropped directly? |
| :--- | :--- | :--- | :---: |
| User stage | `@~` | One per user; private to that user | No |
| Table stage | `@%table_name` | One per table; single target table only | No |
| Named internal stage | `@stage_name` | Database/schema object; shareable via RBAC | Yes |

## 5. Data loading and transformation picks

- Bulk loading: `COPY INTO <table>` (64-day load history; default `ON_ERROR = ABORT_STATEMENT`; supports `VALIDATION_MODE` dry run; compresses automatically via `PUT`).
- Continuous file loading: Snowpipe (serverless, 14-day load history, default `ON_ERROR = SKIP_FILE`).
- Low-latency streaming: Snowpipe Streaming (rows written directly to tables without staged files).
- Semi-structured types: `VARIANT` (max 16 MB compressed per value), `OBJECT`, `ARRAY`; unpack nested arrays with `LATERAL FLATTEN`.
- Declarative pipelines: Dynamic Tables (define target SQL + `TARGET_LAG`, Snowflake manages incremental refresh automatically) vs Streams + Tasks (imperative CDC + scheduling).
- Warehouse billing: per-second billing with a 60-second minimum each time a warehouse starts or resumes.

Practice these details with [20 free COF-C03 questions on PassIT](https://passitstudy.com/en/demo/snowflake_cof_c03/#demo).
