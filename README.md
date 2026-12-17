# Data Engineering Case Studies — Geetha Challa

Write-ups of real production work, sanitized for confidentiality. Employers are described generically, diagrams are redrawn from scratch, and all metrics are ones already shared publicly on my resume. Each covers the problem, constraints, architecture, key decisions, measured results and lessons learned. No employer code, data, system names or screenshots are included.

| # | Case study | Domain | Highlights |
|---|---|---|---|
| 1 | [Migrating 825+ legacy ETL jobs to AWS](01-legacy-etl-migration-to-aws.md) | Banking / loss prevention | Informatica/Teradata → Redshift + EMR/Kinesis, 198 Control-M dependencies → Airflow, data 24h sooner |
| 2 | [A GenAI agent for SQL migration and incident triage](02-genai-migration-agent.md) | Banking | Claude Code agent, RAG with Bedrock + LangChain + OpenSearch/FAISS, LLM-generated data quality rules |
| 3 | [From 24 hours to 1: streaming healthcare data into Snowflake](03-snowflake-cdc-latency.md) | Healthcare / pharmacy | Snowpipe, Streams, Tasks, MERGE-based CDC, latency 24h → 1h |

Format: [TEMPLATE.md](TEMPLATE.md). Before publishing, run through [CONFIDENTIALITY_CHECKLIST.md](CONFIDENTIALITY_CHECKLIST.md).

## Related projects
- [rx-lakehouse](https://github.com/gchalla2503/rx-lakehouse): Airflow → Snowflake → dbt medallion pipeline on public CMS/FDA data
- [rx-ai-analyst](https://github.com/gchalla2503/rx-ai-analyst): text-to-SQL agent and MCP server over that warehouse
