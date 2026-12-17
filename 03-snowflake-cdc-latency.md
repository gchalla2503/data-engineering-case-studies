# From 24 Hours to 1: Streaming Healthcare Data into Snowflake

**Role:** Data Engineer · **Domain:** pharmacy and healthcare analytics · **Stack:** Amazon S3, Snowflake (Snowpipe auto-ingest, Streams, Tasks, MERGE stored procedures), AWS Lambda, AWS Step Functions, dbt, Apache Airflow, GitHub Actions

## TL;DR
- Healthcare data feeds arrived in daily batches, so analytics ran on data up to a day old.
- I built a continuous Snowflake pipeline: Snowpipe auto-ingests files from S3, Streams capture the changes, and Tasks run MERGE procedures to apply them as CDC loads.
- **Data latency dropped from 24 hours to 1 hour**, with HIPAA-aligned access controls and automated data quality checks in place.

## Context
Operations and analytics teams in a pharmacy setting make decisions on inventory and operations data, where a day-old picture is a real limitation. The previous pattern loaded feeds in daily batches, so the freshest answer was always about a day behind.

## Architecture

```mermaid
flowchart LR
  F[Healthcare data feeds] --> S3[(Amazon S3)]
  S3 -->|event notification| SP[Snowpipe<br/>auto-ingest]
  SP --> RAW[(Raw tables)]
  RAW --> ST[[Streams<br/>change capture]]
  ST --> TK[Tasks<br/>MERGE procedures]
  TK --> CUR[(Curated tables)]
  CUR --> DBT[dbt models<br/>tested, under Airflow]
  DBT --> BI[Analytics and dashboards]
  L[Lambda + Step Functions<br/>schema validation, retries, alerts] -.-> S3
```

## How it works
- **Ingestion is event-driven.** Files landing in S3 trigger Snowpipe auto-ingest, so there's no waiting for a nightly window. Event-driven AWS Lambda and Step Functions workflows around the feeds handle schema validation, retries and alerting.
- **Change capture is native.** Snowflake Streams track new and changed rows on the raw tables, so each run processes only what changed.
- **Merges are incremental.** Snowflake Tasks run MERGE stored procedures that apply inserts and updates to curated tables as CDC loads.
- **Downstream modeling stays tested.** dbt models, orchestrated by Airflow and deployed through GitHub Actions CI/CD, build on the curated tables with modular, tested models.

## Data quality and compliance
- Data quality gates and CloudWatch/Grafana alerting catch problems before they reach reporting.
- Access to PHI is governed with column-level permissions, in line with HIPAA requirements.

## Results
- Data latency cut from **24 hours to 1 hour**
- Continuous, incremental CDC loads instead of daily full batches
- Event-driven ingestion with schema validation, retries and alerting

## What I'd do differently
- **Define latency SLAs per feed.** Not every feed needs an hour; setting targets per feed keeps compute focused where freshness matters.
- **Monitor the pipeline's freshness, not only its failures.** Alerting on "data older than X" catches silent stalls that error alerts miss.

## Skills demonstrated
Snowflake (Snowpipe, Streams, Tasks, MERGE), CDC, event-driven ingestion (S3, Lambda, Step Functions), dbt, Airflow, GitHub Actions, data quality, HIPAA-aligned access control
