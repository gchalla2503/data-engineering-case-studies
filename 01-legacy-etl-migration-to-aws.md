# Migrating 825+ Legacy ETL Jobs from Informatica and Teradata to AWS

**Role:** Data Engineer, migration subject-matter expert · **Domain:** loss-prevention, fraud and risk analytics at a large US regional bank · **Stack:** Informatica, Teradata, Control-M → Amazon Redshift, Amazon EMR (PySpark), Amazon Kinesis, Amazon DynamoDB, Apache Airflow on Amazon MWAA, GitHub and Jenkins CI/CD

## TL;DR
- The bank's Loss Prevention Analytics platform ran on more than 825 legacy Informatica/Teradata jobs scheduled by Control-M. It had to move to AWS without disrupting the fraud, risk and compliance teams that depended on it every day.
- I served as the migration SME. Batch workloads moved to Amazon Redshift, real-time paths moved to PySpark streaming on Amazon EMR fed by Kinesis, and 198 Control-M dependencies were rewritten as idempotent Airflow DAGs on Amazon MWAA.
- **Fraud reconciliation data became available 24 hours sooner**, and every migrated dataset shipped with lineage and reconciliation checks, so it was audit-ready from day one.

## Context
Loss-prevention analytics sits on the critical path for a bank. Fraud analysts work alerts from it, risk teams monitor exposure with it, and compliance teams have to be able to show auditors where every number came from. The legacy platform did its job, but its batch-only, scheduler-driven design meant fraud reconciliation data arrived a day later than the business wanted. It also had no path to the near-real-time detection that modern fraud work needs.

The goal was to move the whole platform to AWS: keep every existing output correct, make data available sooner, and add streaming where latency mattered most.

## Constraints
- **No room for silent differences.** Fraud, risk and compliance reporting had to match the legacy outputs before anything was switched over.
- **Audit readiness.** Every migrated dataset needed traceable lineage and reconciliation evidence, not just "it ran."
- **A large, interdependent estate.** 825+ jobs and 198 scheduler dependencies, with orderings that were often implicit rather than documented.
- **Mixed latency needs.** Most workloads were batch, but transaction monitoring needed changes to flow in near real time.

## Architecture

```mermaid
flowchart LR
  subgraph Legacy
    CM[Control-M] --> INF[Informatica jobs] --> TD[(Teradata)]
  end
  subgraph AWS
    SRC[Transaction systems] --> K[Amazon Kinesis]
    K --> EMR[EMR PySpark<br/>streaming CDC]
    DDB[(DynamoDB<br/>account and device<br/>risk flags)] --> EMR
    EMR --> RS[(Amazon Redshift)]
    S3[(Amazon S3)] --> RS
    AF[Airflow on MWAA<br/>idempotent DAGs] --> RS
    AF --> S3
  end
  TD -. data + logic migrated .-> S3
  CM -. 198 dependencies rewritten .-> AF
  RS --> U[Fraud, risk and<br/>compliance teams]
```

Batch workloads land in S3 and are loaded and transformed in Redshift under Airflow orchestration. Transaction changes stream through Kinesis into PySpark jobs on EMR, which enrich each change with account and device risk flags from DynamoDB before writing to Redshift. That gives fraud detection near-real-time data while the batch estate runs on a modern scheduler.

## Approach
**Inventory before migration.** With hundreds of jobs, the first step was to understand the estate: which jobs fed which tables, which ran on which schedule, and which consumers depended on each output. Mapping those dependencies was what made it possible to move jobs in a safe order rather than one at a time.

**Batch vs. streaming by need, not by habit.** Most jobs moved as Redshift batch workloads. Change data for transactions, where latency had real business value, moved to EMR streaming on Kinesis.

**Scheduler rewrite, not lift-and-shift.** The 198 Control-M dependencies were rewritten as Airflow DAGs instead of being copied over one-for-one. Each task was made idempotent, so it can be safely rerun or backfilled. Dynamic task mapping and custom operators replaced repetitive job definitions, and DAG changes were deployed through GitHub and Jenkins CI/CD.

**SQL conversion with automation.** Converting legacy Teradata SQL and Informatica logic was the most repetitive part of the work. I built a Generative AI agent to speed up conversion, unit testing and validation (see [case study 2](02-genai-migration-agent.md)).

## Key decisions and trade-offs
| Decision | Why | Trade-off |
|---|---|---|
| Rewrite Control-M dependencies as Airflow DAGs on MWAA | Code-defined, version-controlled dependencies; reruns and backfills become routine | More up-front work than translating schedules one-for-one |
| Idempotent tasks everywhere | Failed or partial runs can be rerun safely, which removes a whole class of manual recovery | Each task needs a clear write strategy (overwrite or merge) |
| Redshift for batch, EMR + Kinesis for streaming CDC | Use streaming only where latency pays for its complexity | Two processing paths to operate and monitor |
| DynamoDB for risk-flag enrichment | Low-latency lookups inside the streaming job | Another store to keep in sync |

## How we validated it
Correctness was proven with data, not assumed. Migrated outputs were reconciled against the legacy outputs using row counts, totals of key measures and record-level comparisons, and lineage was documented for each dataset. Only datasets that passed reconciliation were promoted for the fraud, risk and compliance teams. That is what made the delivered datasets audit-ready.

## Results
- **825+** legacy Informatica/Teradata jobs migrated to AWS
- **198** Control-M dependencies rewritten as idempotent Airflow DAGs
- Fraud reconciliation data available **24 hours sooner**
- Near-real-time transaction CDC through Kinesis and EMR, enriched with DynamoDB risk flags, for fraud detection
- Audit-ready datasets with lineage and reconciliation checks for fraud, risk and compliance teams

## What I'd do differently
- **Make reconciliation a product from day one.** Comparing old and new outputs was what built trust, so the earlier that tooling is automated and reusable, the faster each later wave moves.
- **Bring automation in early.** The GenAI agent paid off most on repetitive conversion and test writing; starting it sooner would have compounded the savings.
- **Write down implicit dependencies as you find them.** The legacy scheduler hid orderings that only surfaced during the rewrite; capturing them in DAG code early keeps knowledge out of people's heads.

## Skills demonstrated
Cloud data migration, AWS (Redshift, EMR, Kinesis, DynamoDB, S3, MWAA), PySpark streaming, CDC, Apache Airflow (idempotent DAGs, dynamic task mapping, custom operators), Informatica and Teradata, data reconciliation and lineage, CI/CD (GitHub, Jenkins), stakeholder alignment with fraud, risk and compliance teams
