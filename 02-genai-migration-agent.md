# A Generative AI Agent for SQL Migration and Incident Triage

**Role:** Data Engineer · **Domain:** bank data-platform migration · **Stack:** Claude Code, Amazon Bedrock, LangChain, embeddings, Amazon OpenSearch, FAISS, Python

## TL;DR
- Converting hundreds of legacy SQL jobs and triaging migration incidents was slow, manual and repetitive.
- Built an AI agent with Claude Code that converted legacy SQL, generated unit tests and validation checks, and helped triage production incidents; added RAG over job metadata, lineage and runbooks.
- Cut manual review effort and enabled semantic search across 825+ migrated jobs. <TODO: add any number you can share>

## Context
<TODO>

## Architecture
```mermaid
flowchart LR
  J[Job metadata, lineage, runbooks] --> E[Embedding pipeline] --> V[(OpenSearch / FAISS)]
  Q[Engineer question or failing job] --> A[Agent]
  V --> A
  A --> C[SQL conversion + unit tests]
  A --> DQ[Generated data quality rules]
  A --> T[Incident triage summary]
  C & DQ & T --> H[Human review]
```

## How the agent worked
<TODO: inputs, prompt design, tool use, how outputs were validated (tests run automatically?), human-in-the-loop review.>

## Guardrails
<TODO: no production writes, review before merge, how hallucinations were caught.>

## Results
<TODO>

## What I'd do differently
<TODO: e.g. building an eval set earlier, measuring accuracy per job pattern.>

## Skills demonstrated
Generative AI, AI agents, RAG, prompt engineering, Amazon Bedrock, LangChain, vector search, LLM-based data validation, Claude Code
