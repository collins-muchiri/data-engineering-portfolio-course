# Course Plan — Data Engineering Portfolio Course

**Production Cloud Platforms · Analytics Engineering · AI-Powered Evidence Systems**

| | |
|---|---|
| Version | 1.0 (approved planning baseline) |
| Date | 10 December 2026 |
| Status | Plan approved; implementation begins Week 1 |
| Duration | 20 weeks · 10–12 focused hours per week |
| Flagship | Project 1 — Production-Grade Cloud Data Platform |

---

## 1. Design brief

Build and publish three substantial, connected systems that demonstrate the complete lifecycle of data: collecting it, storing it safely, transforming it into trusted information, presenting it to decision-makers, and making supporting evidence searchable.

**Shared course domain — programme performance and service-delivery analytics.** All three projects answer the same kind of business questions asked in public-sector, NGO, development and commercial operations: how is a programme performing across regions and periods; what are service volumes, timeliness, completion rates and spend; which indicators are moving and why. One coherent domain lets a single technical story carry across all three systems and mirrors real development-sector data work.

**Data policy.** Only (a) publicly available datasets with clear reuse terms and (b) synthetic programme, activity, service-delivery and finance records created for the portfolio. No personal data is used anywhere in the course.

**Publishing contract.** Every project publishes six artifacts: architecture, source code, reproduction instructions, automated tests, a short demonstration, and honest measured results — including failures.

---

## 2. Expert review team and brainstorming process

### 2.1 The team

Five independent reviewers pressure-tested the course design:

| # | Role | Review focus |
|---|---|---|
| 1 | Lead Data Engineering Educator (chair) | Sequencing, portfolio narrative, learner workload |
| 2 | Cloud Data Architect (AWS) | Project 1 architecture, cost, security, operability |
| 3 | Analytics Engineer (dbt / warehousing) | Project 2 modelling, testing, metric governance |
| 4 | AI / RAG Engineer | Project 3 retrieval design, evaluation rigor, safety |
| 5 | Curriculum & Assessment Designer | Skill gates, rubrics, evidence of learning |

### 2.2 Process

Four structured rounds:

1. **Diverge** — each member independently proposes approaches for each project.
2. **Build and critique** — members cross-review proposals and surface risks: cost blow-ups, scope creep, unverifiable claims, evaluation gaming.
3. **Converge** — the chair synthesizes one approach per project; disagreements are settled by evidence, not preference.
4. **Consensus and sign-off** — final decisions recorded as C1–C12; every rejected alternative is documented with its reason.

### 2.3 Round 1 — divergent proposals (highlights)

**Project 1 — Cloud Data Platform**

- *Cloud Architect*: batch-first AWS design; bronze/silver/gold zones in S3; Glue Data Catalog + Athena before any Redshift commitment; EventBridge Scheduler + Step Functions for orchestration; cost budgets and tested teardown from day one.
- *Lead Educator*: the flagship must read like a real production platform, not a tutorial — ingestion with data contracts, pagination, retries, checksums, manifests and a quarantine zone for invalid records.
- *Analytics Engineer*: dbt on Athena from the start, so transformations are tested and documented rather than notebook code.
- *RAG Engineer*: disciplined scope — no streaming, no Spark unless a documented workload requires it.
- *Assessment Designer*: acceptance must be observable behaviour — idempotent reruns, quarantined bad records, visible failures — not "it worked once".

**Project 2 — Analytics Engineering Warehouse**

- *Analytics Engineer*: PostgreSQL + dbt Core; raw/staging/intermediate/mart layers; star schema with explicitly stated grain on every fact; surrogate keys with documented natural keys; snapshots and incremental models only where their semantics are right.
- *Cloud Architect*: Docker Compose local stack keeps cost at zero and reproduction trivial; CI with GitHub Actions, pytest and dbt tests.
- *Lead Educator*: the story is raw to trusted, so a deliberate failure demonstration (bad records caught by tests) is part of the deliverable.
- *RAG Engineer*: metric governance — every KPI has exactly one owner definition in code.
- *Assessment Designer*: at least five dashboard measures must reconcile to SQL control queries.

**Project 3 — AI Evidence Platform**

- *RAG Engineer*: evidence discipline first — every answer carries citations validated against retrieved chunk identifiers; abstain when evidence is insufficient; a document registry with versions, licences and checksums.
- *Cloud Architect*: pgvector + PostgreSQL full-text search; hybrid retrieval; no managed vector database needed at this scale.
- *Analytics Engineer*: treat evaluation like data quality — measure Recall@k, Hit Rate@k, MRR/nDCG, context precision/recall, faithfulness, citation validity, abstention quality, p50/p95 latency and cost per query on a fixed golden dataset.
- *Lead Educator*: compare at least two retrieval configurations and publish the numbers, including the worse one.
- *Assessment Designer*: permission-leak and prompt-injection tests are gate criteria, not stretch goals.

### 2.4 Round 2 — critique and risk review

| Risk raised | Mitigation adopted |
|---|---|
| Cost blow-up in Project 1 | Start on Athena; Redshift only with documented workload justification; budgets and alarms; tested teardown |
| Scope creep across projects | Acceptance criteria frozen at plan stage; extensions only after acceptance passes |
| Unverifiable claims | Honest-results policy: measured numbers with disclosed method; failure demos mandatory |
| AI shortcutting the learning | AI-use rules: AI may explain, review and scaffold; the learner must reproduce and explain every line |
| Evaluation gaming in Project 3 | Golden dataset fixed before tuning; never tune on the evaluation set |

### 2.5 Rounds 3 and 4 — convergence and consensus decisions (C1–C12)

- **C1.** One shared domain across all three projects: programme performance and service-delivery analytics.
- **C2.** Four repositories: one course hub plus one public repository per project — separate repos target specific roles better and keep each project self-contained.
- **C3.** Project 1 is the flagship and takes the largest share of build time.
- **C4.** Athena first in Project 1; Redshift only when a documented performance or workload requirement justifies it.
- **C5.** Layered storage everywhere: bronze to silver to gold in Project 1; raw to staging to intermediate to marts in Project 2.
- **C6.** Data contracts, idempotent ingestion, checksums, manifests and quarantine are mandatory in Project 1.
- **C7.** dbt is the transformation layer in both Projects 1 and 2, with tests and docs committed to the repositories.
- **C8.** Every dashboard reconciles to SQL — at least five measures in Project 2, all headline measures in Project 1.
- **C9.** Orchestration uses EventBridge Scheduler + Step Functions (managed, cheap); no self-managed Airflow.
- **C10.** Project 3 ships abstention, citation validation, permission filtering and prompt-injection tests as gate criteria.
- **C11.** Evaluation runs on a fixed golden dataset; at least two configurations are compared; all measured metrics are published, including latency and cost per query.
- **C12.** Every project passes the shared Definition of Done (§7.3) before publication.

### 2.6 Alternatives considered and rejected

| Alternative | Rejected because |
|---|---|
| Kafka / streaming ingestion in Project 1 | Batch programme data; cost and operational burden without learning payoff at this scale |
| Snowflake / BigQuery for Project 2 | Zero-cost local PostgreSQL (Docker) reproduces better and keeps the course free |
| Self-managed Airflow in Project 1 | Step Functions + EventBridge is managed, cheaper and sufficient |
| Monorepo for all projects | Separate repos present better to employers and keep concerns isolated; the hub links them |
| Fine-tuning an LLM in Project 3 | Cost and evaluation burden; RAG with abstention demonstrates evidence discipline better |
| Managed vector database in Project 3 | pgvector at this document scale is sufficient and fully reproducible |
| Spark / EMR in Project 1 | No documented workload requires distributed processing |

---

## 3. Course framework

### 3.1 Audience and prerequisites

- Aspiring and developing data engineers, analytics engineers and data analysts.
- Prerequisites: basic Python, basic SQL, Git fundamentals, comfort with the command line.
- Commitment: 10–12 focused hours per week for 20 weeks.

### 3.2 Learning outcomes

By completion, a learner can:

1. Build and operate an automated AWS data platform with tested, orchestrated pipelines and governed cost.
2. Design a dimensional warehouse and deliver trusted, reconciled business reporting with dbt.
3. Build a retrieval-augmented answering system with verifiable citations, abstention and measured quality.
4. Apply data contracts, testing, observability and security as standard practice, not afterthoughts.
5. Publish honest, reproducible engineering results — including failures and costs.
6. Present each project as verifiable evidence of capability: architecture, code, tests, demo, metrics.

### 3.3 Learning method: understand, implement, explain, verify, improve

1. **Understand:** read a focused reference; write a plain-language explanation.
2. **Implement:** write the smallest working example yourself.
3. **Explain:** describe inputs, outputs, assumptions and failure cases without reading the code.
4. **Verify:** test normal, boundary and failure cases; compare against an independent check.
5. **Improve:** use AI or documentation to review a specific problem, then implement and explain the correction yourself.

**AI-use rules for genuine skill gain:** no wholesale AI-generated submissions; write requirements and algorithms in your own words first; request one concept or review at a time; run code and inspect intermediate data; rebuild one important function or SQL model from memory each week; keep an `engineering-notes.md` of decisions, mistakes and debugging; be able to explain every committed file in a technical interview; cite external code, datasets and AI assistance.

### 3.4 Course structure and week map

| Block | Weeks | Focus | Gate |
|---|---|---|---|
| Foundations | 1–5 | Git/GitHub workflow, Python, APIs and ingestion, SQL, PostgreSQL | Gate A (end of Week 5) |
| Analytics engineering | 6–10 | Data modelling, testing and data quality, dbt foundations and advanced, BI | Gate B (end of Week 10) |
| Cloud data engineering | 11–16 | AWS fundamentals, data lake design, dbt-athena, orchestration, security and deployment, cloud BI | Gate C (end of Week 16) |
| Applied AI and evidence | 17–19 | Document engineering, search and embeddings, RAG and evaluation | Gate D (end of Week 20) |
| Integration and defence | 20 | Portfolio integration, technical walkthrough, interview preparation | Portfolio release |

Project mapping: Project 2 builds through Weeks 6–10 and releases at Week 10; Project 1 builds through Weeks 11–16 and releases at Week 16; Project 3 builds through Weeks 17–20; Week 20 finalizes all repositories. Week 1 creates the repositories and project scaffolding.

### 3.5 The deliverables contract — published for every project

1. **Project architecture** — diagram plus written rationale (`docs/ARCHITECTURE.md`).
2. **Source code** — clean, commented, versioned on GitHub.
3. **Reproduction instructions** — a new engineer can run the project end to end from a clean machine.
4. **Automated tests** — unit, integration and data-quality tests running in CI.
5. **Short demonstration** — screenshots or a short recording of the working system.
6. **Honest performance results** — measured numbers, disclosed method, failures included.

### 3.6 Honest-results policy

- Every published number states how it was measured.
- Failure cases are published deliberately: quarantined records, failing tests, abstained answers.
- No metric is estimated or improved for presentation.
- Cost is reported, not hidden.

### 3.7 Assessment gates

| Gate | End of | Scope | Pass standard |
|---|---|---|---|
| A | Week 5 | Python & SQL | API call with timeout and validation; malformed-row reporting; joins, aggregations, CTEs, window functions; table design with keys and constraints; explain primary vs natural vs surrogate key vs index |
| B | Week 10 | Analytics engineering | State and defend fact grain; build source-to-staging-to-mart DAG; write tests and demonstrate failing data; incremental vs snapshot decision; define and reconcile a KPI to a dashboard |
| C | Week 16 | Cloud data engineering | Explain the S3-Glue-Athena-dbt-BI flow; secure access without committed credentials; explain idempotency, partitioning, retries, quarantine and backfills; diagnose a failed run from logs; estimate cost drivers and tear down safely |
| D | Week 20 | Applied AI & evidence | Explain parsing, chunking, embeddings, lexical and vector retrieval; trace a citation to document version and location; interpret retrieval, grounding, citation, latency and cost metrics; demonstrate correct abstention |

---

## 4. Project 1 — Production-Grade Cloud Data Platform (flagship)

### 4.1 Overview and business problem

Build an automated cloud data platform that ingests public and synthetic programme-performance data with Python, lands immutable source data in Amazon S3, catalogs and queries it with the AWS Glue Data Catalog and Athena, transforms it with dbt, orchestrates scheduled runs, and serves trusted reporting through Power BI.

Business questions: how is a programme performing across regions and periods — service volumes, timeliness, completion and spend — answered from trusted, tested data instead of ad-hoc spreadsheets.

### 4.2 Architecture

```
Sources (public APIs + synthetic CSV)
   |  Python ingestion (requests, boto3, Pydantic) — contracts, pagination,
   |  retries, timeouts, checksums, manifests, idempotency
   v
S3 bronze zone (immutable raw, partitioned Parquet; checksums + manifests;
   |            quarantine zone for invalid records)
   v
AWS Glue Data Catalog -> Amazon Athena (partition-aware SQL)
   v
dbt Core (dbt-athena): silver = cleaned/conformed, gold = analytics marts
   |  data tests, structured logs, documentation
   v
Power BI (Amazon Athena connector + ODBC) — measures reconciled to SQL

Orchestration: EventBridge Scheduler -> Step Functions
   (ingest -> validate -> transform -> test -> notify)
Observability: CloudWatch structured logs, metrics, alarms; runbook
Delivery: GitHub Actions CI/CD; ECS Fargate and/or Glue ETL compute
Security: IAM least privilege, encryption at rest and in transit, managed secrets
```

### 4.3 Technology stack

Python (requests, boto3, Pydantic), Docker, AWS S3, Glue Data Catalog, Athena, dbt Core (dbt-athena), EventBridge Scheduler, Step Functions, ECS Fargate and/or Glue ETL, CloudWatch, GitHub Actions, Power BI with the Amazon Athena ODBC connector.

### 4.4 Build phases and milestones

- **M1 — Design (Weeks 11–12):** business questions and report wireframes; KPI formulas, grain, units, exclusions, freshness; fact/dimension design and source-to-target mappings.
- **M2 — Ingestion:** tested Python loader locally; private S3 raw zone; data contracts and manifests in place.
- **M3 — Catalog and transform:** Glue metadata registration; Athena validation queries; dbt staging, intermediate and gold models with tests.
- **M4 — Orchestrate and operate:** EventBridge Scheduler and Step Functions workflow; structured logging, metrics, alarms; IAM least privilege, encryption, secret management; cost budgets and safeguards.
- **M5 — Report and release (Week 16):** Power BI via Athena ODBC; measure reconciliation; CI/CD; runbooks, architecture diagrams, release instructions, teardown tests.

### 4.5 Acceptance criteria

- [ ] Reproducible scheduled runs; idempotent reruns.
- [ ] Invalid records quarantined with visible failure reporting.
- [ ] dbt tests pass in CI; transformations are tested.
- [ ] Power BI measures reconcile to SQL.
- [ ] Documented costs within budget; teardown documented and tested.
- [ ] Least-privilege IAM, encryption and secret management verified.
- [ ] Public/synthetic source data and licence notes documented.

### 4.6 Deliverables for publication

The six contract artifacts (§3.5) plus a cost report and an operations runbook.

---

## 5. Project 2 — Enterprise Analytics Engineering Warehouse

### 5.1 Overview and business problem

Build a PostgreSQL data warehouse that demonstrates how raw operational data becomes trusted reporting through dimensional modelling, dbt transformations, data-quality controls, historical handling and governed business metrics.

### 5.2 Architecture and stack

Local Docker Compose stack: Python ingestion to raw PostgreSQL tables with audit metadata, then dbt staging to intermediate to marts (star schema), then Power BI Desktop or another SQL-connected BI client. CI with GitHub Actions running pytest and dbt tests; dbt documentation generates the lineage graph.

Stack: PostgreSQL, Docker Compose, Python ingestion, dbt Core (dbt-postgres), GitHub Actions, pytest, dbt tests and documentation, Power BI Desktop (or another SQL-connected BI client).

### 5.3 Dimensional model

- **Facts:** service-delivery events and indicator observations — each with an explicitly stated grain.
- **Dimensions:** date, geography, programme, indicator, partner.
- Surrogate keys with documented natural keys; incremental models and snapshots where their semantics are appropriate.

### 5.4 Data-quality framework

dbt tests for uniqueness, not-null, relationships, accepted values, ranges, freshness and timeliness; custom business-rule tests; source-to-warehouse reconciliation (row counts and control values); a deliberate failure demonstration proving each test catches its targeted defect.

### 5.5 Build phases and milestones

- **M1 — Requirements (Weeks 6–7):** business questions and dashboard requirements; precise KPI definitions with acceptance examples.
- **M2 — Model design (Week 8):** grain statements; star schema and ERD; every model column mapped to a source field and transformation.
- **M3 — Raw layer (Weeks 8–9):** source data loaded into raw PostgreSQL tables with audit metadata.
- **M4 — dbt build (Weeks 9–10):** staging and intermediate models; facts, dimensions and reporting marts.
- **M5 — Quality and history (Week 10):** dbt tests; snapshots or incremental models where needed; failure demonstrations.
- **M6 — Reporting and release (Week 10):** business reports; at least five measures reconciled to SQL; dbt documentation, lineage walkthrough and handover runbook.

### 5.6 Acceptance criteria

- [ ] Repeatable local environment (Docker Compose up produces a working warehouse).
- [ ] Documented grain and metric definitions.
- [ ] Detectable data-quality failures (controlled bad records caught by tests).
- [ ] Correct historical behaviour (snapshot/incremental demonstration).
- [ ] Dashboard metrics reconciled to SQL control queries (at least five measures).
- [ ] Readable dbt lineage and published documentation.

---

## 6. Project 3 — AI-Powered Data and Evidence Platform

### 6.1 Overview and business problem

Build a searchable knowledge system over approved public documents and licensed reference material that answers questions with verifiable citations, preserves document provenance, and abstains when evidence is insufficient.

### 6.2 Architecture and stack

```
Document registry (ID, version, publisher, title, publication date,
                   licence, URL, checksum, page/section, processing versions)
   v
Parsing (PyMuPDF + format-specific parsers; page/section preservation)
   v
Chunking (structural strategies compared and benchmarked)
   v
Indexing (PostgreSQL full-text search + pgvector vector index)
   v
Retrieval (lexical + vector + hybrid ranking; permission filtering;
           optional reranking)
   v
Answer construction (structured outputs from supplied context only)
   v
Citation validation (chunk IDs, URLs, source locations)
   v
Evaluation harness (golden dataset; measured quality, latency, cost)

Interfaces: FastAPI backend; Streamlit front end first; Pydantic contracts
```

Stack: Python, FastAPI, Pydantic, Streamlit, PostgreSQL, pgvector, PostgreSQL full-text search, PyMuPDF and format-specific parsers, Sentence Transformers or a replaceable embedding provider, a pluggable LLM client, pytest and an evaluation framework.

### 6.3 Evaluation framework

- Golden dataset: questions with reference answers and relevant passages — fixed before any tuning.
- Metrics: Recall@k, Hit Rate@k, MRR or nDCG, context precision/recall, answer correctness, faithfulness, citation validity, abstention quality, p50/p95 latency, error rate, cost per query.
- At least two configurations compared on the same dataset; all results published, including the weaker configuration.

### 6.4 Security, privacy and reliability

Permission checks enforced before retrieval; prompt-injection defenses tested against document content; abstention contract as a first-class behaviour; known limitations and failure cases documented.

### 6.5 Build phases and milestones

- **M1 — Contracts (Week 17):** user questions and the expected answer/abstention contract; golden dataset with reference answers and relevant passages.
- **M2 — Registry (Week 17):** approved source and licence policy; document registry with versions and checksums.
- **M3 — Parse and chunk (Weeks 17–18):** parsing preserving page/section locations; structural chunking strategies compared.
- **M4 — Index and retrieve (Week 18):** PostgreSQL full-text + pgvector indexing; retrieval with permission filtering and optional reranking.
- **M5 — Generate and validate (Week 19):** structured answers from supplied context only; citation ID/URL/location validation.
- **M6 — Evaluate and release (Weeks 19–20):** abstention, prompt-injection and access-control tests; evaluation of at least two configurations; published quality, latency and cost results; demo and known limitations.

### 6.6 Acceptance criteria

- [ ] Traceable document versions (registry with checksums).
- [ ] Every answer either validly cited or correctly abstained.
- [ ] No permission leakage in retrieval.
- [ ] Measured retrieval and answer quality on the golden dataset.
- [ ] Documented failure cases and limitations.
- [ ] Latency and cost reported alongside quality.

---

## 7. Shared engineering standards

### 7.1 Repository layout (per project)

```
<project-repo>/
├── README.md            # overview, quickstart, status, links
├── CHANGELOG.md
├── docs/
│   ├── ARCHITECTURE.md  # diagrams and rationale
│   ├── RUNBOOK.md       # operations and recovery
│   └── RESULTS.md       # honest measured results
├── src/                 # application / pipeline code
├── dbt/                 # dbt project (Projects 1 and 2)
├── tests/               # pytest suites
├── infra/               # IAM / IaC where applicable
└── engineering-notes.md # decisions, mistakes, debugging, learning
```

### 7.2 CI/CD

GitHub Actions on every push: lint, then unit tests, then dbt build and test (Projects 1 and 2) or evaluation smoke run (Project 3). Tagged releases from v0.1.0. Branch protection on main.

### 7.3 Definition of done (per project)

- [ ] Code runs end to end from a clean environment.
- [ ] All tests pass in CI.
- [ ] Documentation updated (architecture, runbook, results).
- [ ] Demo captured.
- [ ] Results measured and published with method.
- [ ] Cost within guardrails.
- [ ] Self-review against the reviewer evidence checklist.

### 7.4 Reviewer evidence checklist

Reproduction works from the instructions; tests actually execute; architecture matches implementation; every metric is reproducible from its stated method; no unverifiable claims anywhere in the repository.

### 7.5 Cost and operational guardrails

AWS budgets and alarms on Project 1; local-first design where possible (Projects 2 and 3 run fully locally); scheduled runs sized sensibly; teardown procedures documented and tested.

---

## 8. Repository map

| Repository | Purpose | Status |
|---|---|---|
| `data-engineering-portfolio-course` | Course plan, syllabus, shared standards, links | Plan published |
| `cloud-data-platform` | Project 1 build (flagship) | Scaffolding — Week 1 |
| `analytics-engineering-warehouse` | Project 2 build | Scaffolding — Week 1 |
| `ai-evidence-platform` | Project 3 build | Scaffolding — Week 1 |

## 9. Change log

- **1.0 — 10 December 2026:** initial approved plan; expert brainstorm recorded; consensus decisions C1–C12 adopted.
