# Syllabus — 20-Week Roadmap

**Commitment:** 10–12 focused hours per week.
**Evidence column:** what must exist at the end of each week — evidence, not attendance.

| Week | Module and skills | Practical work | Required evidence |
|---|---|---|---|
| 1 | Engineering workflow: Git, GitHub, branches, pull requests, Linux shell, virtual environments, project planning and technical writing | Create three repositories, issue boards, README files and a local development environment | Clean commits, issue plan, reproducible setup and first architecture sketch |
| 2 | Python foundations: data types, functions, modules, exceptions, files, iterators, type hints and packaging | Build a command-line data loader that reads CSV and JSON, validates rows and produces a summary | Python package, type hints, tests and command-line usage notes |
| 3 | APIs and ingestion: HTTP methods, status codes, pagination, timeouts, retries, rate limits, JSON and API contracts | Ingest a public API and a synthetic CSV; capture metadata and errors | API client, source contract, audit manifest and pagination tests |
| 4 | SQL foundations: SELECT, filtering, joins, aggregation, CTEs, subqueries, window functions, NULL behaviour and date handling | Answer business questions from a relational dataset using SQL only | SQL query collection and written explanations of five queries |
| 5 | PostgreSQL: schemas, data types, constraints, keys, indexes, transactions, roles and query plans | Load the sample data into PostgreSQL and design raw/staging schemas | ERD, schema DDL, role setup and reconciliation queries |
| 6 | Data modelling: business process analysis, grain, facts, dimensions, star schemas, surrogate keys, slowly changing dimensions | Model service-delivery and indicator observations | Dimensional model, grain statements and source-to-target map |
| 7 | Testing and data quality: pytest, fixtures, unit/integration tests, dbt generic and singular tests, quality dimensions | Introduce controlled bad records and prove each test detects them | Test matrix, passing/failing test outputs and quality report |
| 8 | dbt foundations: profiles, sources, staging, refs, materializations, tests, documentation and lineage | Build PostgreSQL staging and intermediate models with dbt | Working dbt project, lineage graph and generated documentation |
| 9 | dbt advanced: marts, snapshots, incremental models, macros, seeds, unit tests and model selection | Build a tested dimensional warehouse and handle a source update | Fact/dimension marts, historical-change demo and dbt build results |
| 10 | BI and business communication: semantic models, relationships, measures, filter context, visual design and KPI definitions | Build a dashboard from trusted warehouse marts | Report, metric dictionary and SQL reconciliation evidence |
| 11 | AWS fundamentals: regions, IAM, roles, S3, encryption, bucket policies, CLI, billing and budgets | Create a private development bucket and upload versioned sample data | Architecture diagram, access policy explanation and cost notes |
| 12 | Data lake design: bronze/silver/gold, Parquet, partitioning, schema evolution, Glue Catalog and Athena | Store raw and curated data in S3 and query it with Athena | S3 layout, Glue tables, Athena SQL and scan-cost comparison |
| 13 | Cloud transformations: dbt-athena setup, SQL models, tests, materializations and partition-aware queries | Transform curated S3 data into a tested gold mart | dbt-athena project, test output and query performance notes |
| 14 | Orchestration and operations: EventBridge Scheduler, Step Functions, ECS tasks/Glue jobs, retries, failure state and runbooks | Schedule the complete Project 1 pipeline and simulate a source failure | Workflow definition, run identifiers, logs, alarms and recovery notes |
| 15 | Cloud security and deployment: least privilege, secrets, encryption, OIDC, Docker, GitHub Actions and environment separation | Add CI checks and controlled deployment; test teardown | CI workflow, security review checklist and deployment/cleanup guide |
| 16 | Cloud BI integration and flagship release: Athena connector, ODBC, Power BI semantic model, refresh and licensing constraints | Connect Power BI to Athena and publish the Project 1 demo package | Dashboard, end-to-end demo and cloud platform release report |
| 17 | Document engineering: PDF/HTML parsing, metadata, provenance, checksums, text normalization and chunking | Build a document registry and parser that preserves page/section locations | Parser tests, versioned document registry and chunk inspection tool |
| 18 | Search and embeddings: information retrieval, keyword search, vector similarity, embeddings, PostgreSQL full-text and pgvector | Build keyword and vector retrieval over approved documents | Search API, indexed corpus and labelled retrieval benchmark |
| 19 | RAG application and evaluation: context construction, structured outputs, citations, abstention, prompt injection, faithfulness, latency and cost | Implement grounded answers and compare retrieval configurations | Working application, golden evaluation set and RAG evaluation report |
| 20 | Portfolio integration and technical defence: architecture explanation, debugging, trade-offs, demonstration and interview preparation | Finalize all repositories and deliver a live or recorded technical walkthrough | Three release-ready projects, portfolio landing page and individual skills assessment |

---

## Skill gates

Do not move forward on a copied working example. Pass the gate first.

### Gate A — Python and SQL (end of Week 5)

The learner can independently:

- Write a Python program that calls an API, handles a timeout and validates a response.
- Parse CSV/JSON and report malformed rows without losing the full run context.
- Write SQL joins, aggregations, CTEs and window functions.
- Design PostgreSQL tables with keys, constraints and sensible types.
- Explain the difference between a primary key, natural key, surrogate key and index.

### Gate B — Analytics engineering (end of Week 10)

The learner can independently:

- State the grain of a fact table and defend its dimensions.
- Build and explain a dbt source-to-staging-to-mart DAG.
- Write data tests and demonstrate a failing-data example.
- Explain when to use an incremental model versus a snapshot.
- Define a KPI precisely and reconcile it from the warehouse to a dashboard.

### Gate C — Cloud data engineering (end of Week 16)

The learner can independently:

- Explain the S3, Glue, Athena, dbt, orchestration and BI data flow.
- Configure secure access without committing credentials.
- Explain idempotency, partitioning, retries, quarantine and backfills.
- Diagnose a failed pipeline from its run ID and structured logs.
- Estimate the main cost drivers and safely tear down the development stack.

### Gate D — Applied AI and evidence (end of Week 20)

The learner can independently:

- Explain parsing, chunking, embeddings, lexical retrieval and vector retrieval.
- Trace an answer citation to the exact document version and source location.
- Explain why fluent answers may still be unsupported.
- Calculate and interpret retrieval, grounding, citation, latency and cost metrics.
- Demonstrate a correct abstention when the evidence is insufficient.

---

## Weekly study routine (10–12 hours)

| Activity | Time per week | Purpose |
|---|---:|---|
| Focused learning and official documentation | 2 hours | Understand one concept at a time |
| Independent coding and SQL practice | 4 hours | Build the skill rather than only observe it |
| Project implementation | 3 hours | Apply skills to the portfolio |
| Testing, debugging and code review | 1–2 hours | Verify quality and learn from failure |
| Notes and technical explanation | 1 hour | Build interview-ready understanding |

---

## Learning resources

Prefer official documentation and practical exercises. Check currently supported versions when starting a module.

### Python, SQL and PostgreSQL

- Python tutorial: https://docs.python.org/3/tutorial/
- Python Packaging User Guide: https://packaging.python.org/
- PostgreSQL documentation: https://www.postgresql.org/docs/
- SQLBolt interactive SQL lessons: https://sqlbolt.com/

### AWS and cloud data engineering

- AWS S3 security best practices: https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html
- Amazon Athena documentation: https://docs.aws.amazon.com/athena/latest/ug/what-is.html
- AWS Glue Data Catalog: https://docs.aws.amazon.com/glue/latest/dg/catalog-and-crawler.html
- EventBridge Scheduler with Step Functions: https://docs.aws.amazon.com/step-functions/latest/dg/using-eventbridge-scheduler.html
- AWS Step Functions with ECS/Fargate: https://docs.aws.amazon.com/step-functions/latest/dg/connect-ecs.html

### dbt and analytics engineering

- dbt documentation: https://docs.getdbt.com/
- dbt Athena setup: https://docs.getdbt.com/docs/local/connect-data-platform/athena-setup
- dbt tests: https://docs.getdbt.com/reference/commands/test
- dbt continuous integration: https://docs.getdbt.com/docs/deploy/continuous-integration
- dbt incremental models and snapshots: https://docs.getdbt.com/best-practices/how-we-handle-cdc/2-choosing-incremental-or-snapshots

### Power BI

- Power BI Amazon Athena connector: https://learn.microsoft.com/en-us/power-query/connectors/amazon-athena
- Power BI licensing: https://learn.microsoft.com/en-us/power-bi/fundamentals/end-user-license

### Retrieval and RAG evaluation

- Sentence Transformers: https://www.sbert.net/
- pgvector: https://github.com/pgvector/pgvector
- RAG evaluation overview and metrics: https://langfuse.com/resources/engineering/rag-evaluation
- Ragas documentation: https://docs.ragas.io/
