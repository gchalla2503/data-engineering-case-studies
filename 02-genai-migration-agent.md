# A Generative AI Agent for SQL Migration and Incident Triage

**Role:** Data Engineer · **Domain:** data-platform migration at a large US regional bank · **Stack:** Claude Code, Amazon Bedrock, LangChain, embeddings, Amazon OpenSearch, FAISS, Python, SQL

## TL;DR
- Migrating 825+ legacy Informatica/Teradata jobs to AWS ([case study 1](01-legacy-etl-migration-to-aws.md)) meant a lot of repetitive engineering work: converting SQL, writing unit tests, validating data, and triaging incidents in production.
- I built a Generative AI agent with Claude Code that automated legacy SQL conversion, unit testing, data validation and production incident triage. LLM-based validation and prompt engineering generated data quality rules and flagged anomalies.
- I designed RAG workflows with Amazon Bedrock and LangChain that index job metadata, lineage and runbooks into vector stores (Amazon OpenSearch, FAISS), enabling semantic search across all 825+ migrated jobs. The result: **less manual review effort** during migration and faster answers during incident triage.

## Context
A migration of this size is mostly the same few tasks repeated hundreds of times. A legacy job's SQL has to be rewritten for the new platform, tests have to prove it behaves the same, data has to be validated, and when something breaks in production someone has to work out which job, which dependency and which runbook apply. Done by hand, that review effort grows with every job, and the knowledge needed to triage incidents lives in scattered metadata, lineage documents and runbooks.

## What I built

```mermaid
flowchart LR
  subgraph Knowledge["Knowledge base (RAG)"]
    J[Job metadata] --> E[Embedding pipeline<br/>Bedrock + LangChain]
    L[Lineage] --> E
    R[Runbooks] --> E
    E --> V[(Amazon OpenSearch / FAISS)]
  end
  subgraph Agent["Claude Code agent"]
    C[Legacy SQL conversion]
    T[Unit test generation]
    Q[LLM-generated data quality rules<br/>and anomaly flags]
    I[Incident triage]
  end
  V --> I
  V --> C
  C & T & Q & I --> H[Engineer review]
  H --> P[Merged / deployed]
```

**1. SQL conversion and testing.** The agent takes a legacy job's SQL and produces the equivalent for the target platform, along with unit tests for the converted logic. Engineers review the output rather than writing everything from scratch.

**2. LLM-based data validation.** Using prompt engineering, the agent generates data quality rules for migrated datasets and flags anomalies, which add to the reconciliation checks rather than replace them.

**3. RAG for semantic search and triage.** An embedding pipeline built with Amazon Bedrock and LangChain indexes job metadata, lineage and runbooks into Amazon OpenSearch and FAISS. Engineers can ask in plain language which jobs touch a table, what feeds a failing job or how a similar issue was handled before, across all 825+ migrated jobs. The agent uses the same retrieval during production incident triage.

## Guardrails and human review
The agent speeds engineers up; it doesn't replace their judgment. Its conversions, tests and rules go through engineer review before they're used, and data correctness is still proven by reconciliation against legacy outputs. Retrieval keeps triage answers grounded in the team's own metadata, lineage and runbooks rather than in the model's general knowledge.

## Results
- Automated legacy SQL conversion, unit testing, data validation and production incident triage, **cutting manual review effort**
- Auto-generated data quality rules and anomaly flags through LLM-based validation
- Semantic search across **825+ migrated jobs** during migration and incident triage

## What I'd do differently
- **Build an evaluation set early.** A fixed set of representative legacy jobs with known-good conversions makes it possible to measure the agent's accuracy and catch regressions when prompts or models change. I applied this lesson in [rx-ai-analyst](https://github.com/gchalla2503/rx-ai-analyst), which ships with a golden question set.
- **Track accuracy by job pattern.** Some kinds of legacy logic convert cleanly and others need heavy rework; measuring that tells you where automation is worth it.
- **Treat the knowledge base as a product.** RAG answers are only as good as the metadata, lineage and runbooks behind them, so keeping them current pays off directly.

## Skills demonstrated
Generative AI, AI agents, Claude Code, RAG, Amazon Bedrock, LangChain, embeddings, vector search (Amazon OpenSearch, FAISS), prompt engineering, LLM-based data validation, SQL migration, incident triage
