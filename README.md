# Snowflake SnowPro Core (COF-C03) study guide

Blueprint breakdown, architecture and caching reference, data loading comparison, and self-check questions for `COF-C03` (the 2026 replacement for `COF-C02`).

> Want to test your SnowPro readiness? Try [20 free COF-C03 practice questions on PassIT](https://passitstudy.com/en/certifications/snowflake_cof_c03/) with no sign-up, instant explanations, and domain score breakdown. Also available in [Spanish](https://passitstudy.com/certifications/snowflake_cof_c03/) and [Portuguese](https://passitstudy.com/pt-br/certifications/snowflake_cof_c03/).

## Exam snapshot

| Field | Details |
| :--- | :--- |
| Exam | Snowflake SnowPro Core Certification (`COF-C03`) |
| Questions | 100 (multiple-choice, multi-select, true/false) |
| Time limit | 115 minutes |
| Passing score | 750 on a scaled 0 to 1000 scale |
| Official page | [learn.snowflake.com/en/certifications/snowpro-core](https://learn.snowflake.com/en/certifications/snowpro-core/) |

## Domain weights (COF-C03)

| Domain | Weight | Core focus |
| :--- | :---: | :--- |
| 1. Snowflake AI Data Cloud features and architecture | 31% | Three-layer architecture, editions, virtual warehouses, Cortex AI, Snowpark, Iceberg, replication |
| 2. Performance optimization, querying, and transformation | 21% | Micro-partitions, clustering, caches, Query Profile, Search Optimization, Streams, Tasks, Dynamic Tables |
| 3. Account management and data governance | 20% | RBAC system roles, masking and row access policies, tags, Time Travel, Fail-safe, Resource Monitors |
| 4. Data loading, unloading, and connectivity | 18% | Stages (user/table/named/external), `COPY INTO`, Snowpipe, Snowpipe Streaming, `VARIANT` semi-structured data |
| 5. Data collaboration | 10% | Secure Data Sharing, Reader Accounts, Data Exchange, Snowflake Marketplace, Clean Rooms |

See [CHEATSHEET.md](./CHEATSHEET.md) for table types, cache retention, RBAC role hierarchy, and loading method selection.

## Distinctions tested heavily on COF-C03

1. Scale UP vs scale OUT virtual warehouses. Scaling UP (changing size, e.g. Small to Large) gives each query more compute/memory to reduce query runtime or eliminate spilling. Scaling OUT (multi-cluster warehouse) adds clusters to handle concurrency and eliminate queuing.
2. Time Travel vs Fail-safe. Time Travel lets users query, clone, or undrop historical data directly (1 day Standard; up to 90 days Enterprise for permanent tables; max 1 day for transient/temporary tables). Fail-safe is a fixed 7-day disaster recovery window for permanent tables only, accessible strictly through Snowflake Support.
3. Result cache vs Local Disk (Warehouse) cache. Result cache lives in Cloud Services for 24 hours, needs no running warehouse, and returns instant results if the exact query and underlying table data have not changed. Local Disk SSD cache lives on the virtual warehouse and is purged when the warehouse suspends.
4. `COPY INTO` vs Snowpipe vs Snowpipe Streaming. Bulk batch loads use `COPY INTO` on a user-managed warehouse. Continuous micro-batch file ingestion uses serverless Snowpipe. Low-latency row-by-row ingestion without staging files uses Snowpipe Streaming.

## Quick self-check questions

### 1. Eliminating query queuing during morning BI spikes
A Medium virtual warehouse runs fast for single queries, yet 40 concurrent dashboard users experience long queuing delays between 08:30 and 09:30. Which change solves queuing most directly?

- A) Enable a multi-cluster warehouse (scale out) with auto-scaling policy
- B) Convert all tables to temporary tables
- C) Disable the query result cache
- D) Increase Time Travel retention to 90 days

<details>
<summary>Show answer and explanation</summary>

Correct answer: A.

Queuing is a concurrency bottleneck, not a single-query memory bottleneck. Multi-cluster warehouses (Enterprise Edition and above) automatically spin up extra clusters to absorb concurrent BI queries and scale back down when traffic drops.

</details>

### 2. Deduplication memory window of `COPY INTO`
By default, how long does Snowflake's load metadata remember previously loaded files for a table when running bulk `COPY INTO <table>`?

- A) 14 days
- B) 64 days
- C) 90 days
- D) 365 days

<details>
<summary>Show answer and explanation</summary>

Correct answer: B.

Bulk `COPY INTO` retains load history metadata for 64 days (whereas Snowpipe retains load history for 14 days). Re-running `COPY INTO` on unchanged files inside that window skips them unless `FORCE = TRUE` is set.

</details>

### 3. Who pays for compute in Secure Data Sharing
A Provider shares a database with a Consumer account using standard Snowflake Secure Data Sharing (not a Reader Account). Who pays for storage and who pays for query compute?

- A) Provider pays for both storage and compute
- B) Provider pays for storage; Consumer pays for compute using their own virtual warehouses
- C) Consumer pays for both storage and compute
- D) Snowflake waives both storage and compute

<details>
<summary>Show answer and explanation</summary>

Correct answer: B.

Secure Data Sharing grants live metadata access with zero physical copy. Storage stays on the Provider's bill, while the Consumer runs queries on their own warehouses and pays compute. (For a Reader Account, the Provider pays both storage and compute.)

</details>

## Suggested 3-week study plan

- Week 1: Architecture layers, editions, virtual warehouse billing/sizing, Cortex AI functions, and Snowpark basics.
- Week 2: Micro-partitions, Query Profile diagnostics, caches, Streams/Tasks/Dynamic Tables, and data loading (`PUT`/`GET`, stages, `COPY INTO`, Snowpipe).
- Week 3: RBAC hierarchy, dynamic data masking, row access policies, Time Travel/Fail-safe, Secure Data Sharing, and 100-question timed mocks.

## Practice more

- Explained sample questions (no sign-up): [Read SnowPro Core practice questions](https://passitstudy.com/en/certifications/snowflake_cof_c03/practice/) ([ES](https://passitstudy.com/certifications/snowflake_cof_c03/practice/) | [PT-BR](https://passitstudy.com/pt-br/certifications/snowflake_cof_c03/practice/))
- Free 20-question timed mock exam: [Start free COF-C03 practice exam](https://passitstudy.com/en/demo/snowflake_cof_c03/#demo)
- Full COF-C03 study pack (1,121 explained questions, 120 flashcards, 48 cheatsheet cards, and 5-chapter guide in EN/ES/PT, EUR 2.99 one-time): [PassIT SnowPro Core page](https://passitstudy.com/en/certifications/snowflake_cof_c03/)

## Related free study guides

[CompTIA SecAI+ (CY0-001)](https://github.com/jsaproject/comptia-secai-plus-study-guide) | [ISACA AAISM](https://github.com/jsaproject/isaca-aaism-study-guide) | [ISACA AAIA](https://github.com/jsaproject/isaca-aaia-study-guide) | [ISO/IEC 42001 Lead Implementer](https://github.com/jsaproject/iso-42001-lead-implementer-study-guide) | [IAPP CIPP/E](https://github.com/jsaproject/iapp-cippe-study-guide) | [Databricks GenAI Engineer](https://github.com/jsaproject/databricks-genai-engineer-study-guide) | [HashiCorp Terraform Associate (004)](https://github.com/jsaproject/hashicorp-terraform-associate-004-study-guide) | [IAPP AIGP](https://github.com/jsaproject/iapp-aigp-study-guide) | [Microsoft AI-103](https://github.com/jsaproject/azure-ai-103-study-guide)
