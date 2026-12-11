# Complete Engineering Course Outline — Data Engineering Portfolio Course

**Compact syllabus for beginner-to-intermediate self-learners** · 20 weeks · 10–12 focused hours/week · Companion to [COURSE_PLAN.md](https://github.com/collins-muchiri/data-engineering-portfolio-course/blob/main/COURSE_PLAN.md) and [SYLLABUS.md](https://github.com/collins-muchiri/data-engineering-portfolio-course/blob/main/SYLLABUS.md), which carry the full detail. Repositories: [data-engineering-portfolio-course](https://github.com/collins-muchiri/data-engineering-portfolio-course) (hub), [cloud-data-platform](https://github.com/collins-muchiri/cloud-data-platform), [analytics-engineering-warehouse](https://github.com/collins-muchiri/analytics-engineering-warehouse), [ai-evidence-platform](https://github.com/collins-muchiri/ai-evidence-platform).

## Who this course is for

Beginners who know basic Python, basic SQL and Git, and intermediate practitioners who want production-grade depth in cloud data platforms, analytics engineering and applied AI evidence systems. Shared domain throughout: **programme performance and service-delivery analytics** — the data work done in public-sector, NGO, development and commercial operations. All datasets are public or synthetic; no personal data.

## Learning method

Understand → implement → explain → verify → improve. AI tools may explain and review, but you must reproduce and explain every committed line; keep an `engineering-notes.md` in each repo. Every project publishes the same six artifacts: architecture, source code, reproduction instructions, automated tests, a short demo, and honest measured results including failures.

## Course structure and modules

| Module | Weeks | Key topics | You build | Gate |
|---|---|---|---|---|
| 1 · Engineering workflow | 1 | Git/GitHub, branches and PRs, shell, virtual environments, technical writing | Course hub, three project repos, first architecture sketch | — |
| 2 · Python foundations | 2 | Types, functions, modules, exceptions, files, iterators, type hints, packaging | CLI data loader (CSV/JSON) with validation and tests | — |
| 3 · APIs and ingestion | 3 | HTTP, status codes, pagination, timeouts, retries, rate limits, JSON contracts | Public-API + synthetic-CSV ingestion with audit manifest | — |
| 4 · SQL foundations | 4 | Joins, aggregation, CTEs, subqueries, window functions, NULL behaviour, dates | Business questions answered in pure SQL | — |
| 5 · PostgreSQL | 5 | Schemas, constraints, keys, indexes, transactions, roles, query plans | Load sample data; design raw/staging schemas; ERD | **A** |
| 6 · Data modelling | 6 | Business-process analysis, grain, facts, dimensions, star schemas, surrogate keys, SCD | Dimensional model of service-delivery and indicator data | — |
| 7 · Testing and data quality | 7 | pytest, fixtures, unit/integration tests, dbt generic and singular tests, quality dimensions | Controlled bad records proven caught | — |
| 8 · dbt foundations | 8 | Profiles, sources, staging, refs, materializations, docs, lineage | PostgreSQL staging + intermediate dbt models | — |
| 9 · dbt advanced | 9 | Marts, snapshots, incremental models, macros, seeds, unit tests | Tested dimensional warehouse; historical-change demo | — |
| 10 · BI and communication | 10 | Semantic models, relationships, measures, filter context, KPI definitions | Dashboard over trusted marts; metric dictionary | **B** + Project 2 release |
| 11 · AWS fundamentals | 11 | Regions, IAM, roles, S3, encryption, bucket policies, CLI, billing, budgets | Private dev bucket with versioned sample data | — |
| 12 · Data lake design | 12 | Bronze/silver/gold, Parquet, partitioning, Glue Catalog, Athena | S3 layout; Athena queries; scan-cost comparison | — |
| 13 · Cloud transformations | 13 | dbt-athena setup, SQL models, tests, materializations, partition pruning | Tested gold mart on Athena | — |
| 14 · Orchestration and operations | 14 | EventBridge Scheduler, Step Functions, ECS/Glue, retries, failure states, runbooks | Scheduled end-to-end pipeline; simulated failure | — |
| 15 · Cloud security and deployment | 15 | Least privilege, secrets, encryption, OIDC, Docker, GitHub Actions, env separation | CI checks; controlled deployment; tested teardown | — |
| 16 · Cloud BI + flagship release | 16 | Athena connector, ODBC, Power BI semantic model, refresh, licensing | Power BI over Athena; Project 1 demo package | **C** + Project 1 release |
| 17 · Document engineering | 17 | PDF/HTML parsing, metadata, provenance, checksums, normalization, chunking | Document registry; page-preserving parser | — |
| 18 · Search and embeddings | 18 | Information retrieval, keyword search, vector similarity, PostgreSQL FTS, pgvector | Keyword + vector retrieval; labelled retrieval benchmark | — |
| 19 · RAG and evaluation | 19 | Context construction, structured outputs, citations, abstention, prompt injection, faithfulness, latency, cost | Grounded answers; two-config evaluation on a frozen golden set | — |
| 20 · Integration and defence | 20 | Architecture explanation, debugging, trade-offs, demonstration, interview prep | Finalize all repos; portfolio landing page; live walkthrough | **D** + full portfolio release |

## Skill gates (pass before moving on)

- **Gate A (Week 5):** call an API with timeout and validation from memory; parse malformed rows without losing run context; write joins/aggregations/CTEs/window functions; design tables with keys and constraints; explain primary vs natural vs surrogate key vs index.
- **Gate B (Week 10):** state and defend a fact's grain; build a source-to-staging-to-mart DAG; write tests and demonstrate failing data; decide incremental vs snapshot; define a KPI and reconcile it warehouse → dashboard.
- **Gate C (Week 16):** explain the S3 → Glue → Athena → dbt → BI flow; configure secure access without committed credentials; explain idempotency, partitioning, retries, quarantine, backfills; diagnose a failed run from its run ID and structured logs; estimate cost drivers and tear down safely.
- **Gate D (Week 20):** explain parsing, chunking, embeddings, lexical and vector retrieval; trace a citation to document version and page; interpret retrieval, grounding, citation, latency and cost metrics; demonstrate a correct abstention.

## Weekly routine (10–12 hours)

Focused learning + official docs 2 h · independent coding/SQL practice 4 h · project implementation 3 h · testing, debugging, code review 1–2 h · notes and technical explanation 1 h.

## Project release points

- **Week 10:** analytics-engineering-warehouse v0.2.0 (Gate B) — v0.1.0 lands earlier by merging its open implementation PR.
- **Week 16:** cloud-data-platform v0.2.0 hosted / v1.0.0 monitored and demonstrated (Gate C).
- **Week 20:** ai-evidence-platform v1.0.0 (Gate D) and the integrated portfolio release.

## Honest-results policy and data policy

Every published number states how it was measured; failure cases (quarantined records, failing tests, abstained answers) are published deliberately; cost is reported, never hidden. Only public datasets with clear reuse terms and synthetic programme records; no personal data anywhere.

## Primary resources

Official documentation first (syllabus carries the full curated list): Python tutorial and Packaging Guide; PostgreSQL docs; SQLBolt; AWS S3 security, Athena, Glue Catalog, EventBridge Scheduler + Step Functions docs; dbt docs (Athena setup, tests, CI, CDC best practice); Power BI Athena connector and licensing docs; Sentence Transformers, pgvector, RAG-evaluation references.
