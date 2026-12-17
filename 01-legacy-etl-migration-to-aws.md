# Migrating 825+ Legacy ETL Jobs from Informatica/Teradata to AWS

**Role:** Data Engineer, migration SME · **Domain:** loss-prevention and fraud analytics at a US bank · **Stack:** Informatica, Teradata, Control-M → Amazon Redshift, EMR (PySpark), Kinesis, Airflow on MWAA, GitHub/Jenkins CI/CD

## TL;DR
- 825+ legacy Informatica/Teradata jobs feeding loss-prevention analytics needed to move to AWS without breaking fraud and compliance reporting.
- Migrated batch workloads to Redshift and real-time paths to EMR streaming on Kinesis, and rewrote 198 Control-M dependencies as idempotent Airflow DAGs.
- Fraud reconciliation data became available **24 hours sooner**, with audit-ready lineage and reconciliation checks.

## Context
<TODO: 1 paragraph. Why migrate (cost, licensing, scalability, real-time needs), who consumed the data (fraud, risk, compliance teams).>

## Constraints
<TODO: volumes, SLAs, audit requirements, parallel-run period, cutover windows, legacy SQL dialect differences.>

## Architecture
```mermaid
flowchart LR
  subgraph Legacy
    INF[Informatica jobs] --> TD[(Teradata)]
    CM[Control-M] --> INF
  end
  subgraph AWS
    S3[(S3)] --> RS[(Redshift<br/>batch)]
    K[Kinesis] --> EMR[EMR PySpark<br/>streaming] --> RS
    DDB[(DynamoDB<br/>risk flags)] --> EMR
    AF[Airflow on MWAA] --> RS
  end
  TD -. migrate .-> S3
  CM -. rewrite .-> AF
```
<TODO: walk through the diagram.>

## Migration approach
<TODO: inventory and dependency mapping, wave planning, pattern library for common job types, how SQL was converted (link to case study 2), testing.>

## Key decisions and trade-offs
| Decision | Options | Why | Trade-off |
|---|---|---|---|
| Control-M → Airflow DAGs with dynamic task mapping | Lift-and-shift scheduler, Step Functions | <TODO> | <TODO> |
| Batch to Redshift, real-time to EMR + Kinesis | All-batch, all-streaming | <TODO> | <TODO> |
| Idempotent tasks | — | Safe reruns and backfills | <TODO> |

## How we validated it
<TODO: row-count and aggregate reconciliation, parallel runs, lineage, sign-off with fraud/risk/compliance.>

## Results
- 825+ jobs migrated
- 198 Control-M dependencies rewritten as Airflow DAGs
- Fraud reconciliation data available 24 hours sooner
- <TODO: anything else you can claim>

## What I'd do differently
<TODO>

## Skills demonstrated
Cloud migration, AWS (Redshift, EMR, Kinesis, MWAA, DynamoDB), PySpark, Airflow, CDC, data validation, CI/CD, stakeholder management
