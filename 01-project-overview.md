# Portfolio Project Overview — Four-Repository Assessment

**Owner:** collins-muchiri (Muchiri Collins Kamama) · **Assessment date:** 11 December 2026 · **Scope:** the active four-repository Data Engineering Portfolio Course portfolio

| # | Repository | Course role | Build window | Release gate |
|---|---|---|---|---|
| 1 | [cloud-data-platform](https://github.com/collins-muchiri/cloud-data-platform) | Project 1 (flagship) | Weeks 11–16 | Week 16, Gate C |
| 2 | [analytics-engineering-warehouse](https://github.com/collins-muchiri/analytics-engineering-warehouse) | Project 2 | Weeks 6–10 | Week 10, Gate B |
| 3 | [ai-evidence-platform](https://github.com/collins-muchiri/ai-evidence-platform) | Project 3 | Weeks 17–20 | Week 20, Gate D |
| 4 | [data-engineering-portfolio-course](https://github.com/collins-muchiri/data-engineering-portfolio-course) | Course hub (plan + syllabus) | Weeks 1–20 (continuous) | Week 20, portfolio release |

All four repositories were created on 10 December 2026 and are on schedule at "Week 1". Each has an approved specification (COURSE_PLAN.md v1.0, consensus decisions C1–C12) and each project README already freezes its acceptance criteria. Nothing is off-plan; the work below is execution, not redesign.

---

## 1. cloud-data-platform — Project 1 (flagship)

**Description.** Production-grade AWS data platform: Python ingestion with data contracts → private S3 bronze zone → AWS Glue Data Catalog + Athena → dbt (dbt-athena) staging and gold models → Power BI, with EventBridge Scheduler + Step Functions orchestration, CloudWatch observability, least-privilege IAM and GitHub Actions CI/CD.

**Current status — approximately 15% built, on plan.**
- **Merged to `main`:** a working local vertical slice — `src/cloud_platform/contracts.py` (field contract, type/enum/date/amount validation), `src/cloud_platform/ingest.py` (SHA-256 checksums, immutable run manifests, idempotent reprocessing, month-partitioned bronze output, quarantine of invalid rows, optional boto3 S3 upload with SSE), `src/cloud_platform/cli.py`, four pytest suites covering quarantine, idempotency, partitioning and fail-fast contract validation; a dbt project skeleton (`dbt_project.yml`, `profiles.yml.example`, one staging model, one mart model, minimal `schema.yml` and `sources.yml`); CI running pytest on Python 3.11 and 3.12; Dockerfile; `docs/ARCHITECTURE.md` (implemented slice + AWS target), `docs/RESULTS.md` (honest placeholder log), and a strong `docs/RELEASE_AND_DEPLOYMENT_PLAN.md` defining gates M0–M7.
- **Not built yet:** the entire AWS side — Terraform infrastructure (no `infra/` directory exists), Glue catalog registration and Athena validation queries, a dbt-athena profile plus partition-aware models with a full test suite, orchestration (Step Functions state machine, EventBridge schedule, ECS task definitions), structured logging and CloudWatch alarms, least-privilege IAM, cost budgets, the deploy/tag CI workflow, Power BI reconciliation, measured results and the v0.2.0/v1.0.0 releases.
- **PRs:** no open PRs. CI is green on `main`.

## 2. analytics-engineering-warehouse — Project 2

**Description.** Local PostgreSQL 16 dimensional warehouse (Docker Compose) with dbt staging → marts, dbt data-quality tests, historical handling, governed KPIs reconciled to SQL, Power BI reporting.

**Current status — approximately 45% built, ahead of its build window.**
- **`main`:** specification-grade README only.
- **Pull request #1 (open, unmerged, mergeable state clean):** "Build v0.1.0 analytics engineering warehouse" — 34 files, +553/−98, 39 commits. Contains the full v0.1.0 baseline: `docker-compose.yml` (PostgreSQL 16 with healthcheck), dbt project (4 staging models, `dim_date`, `dim_geography`, `dim_partner`, `dim_programme`, `fct_service_delivery`, `mart_programme_performance`), `schema.yml` with generic tests and relationships, `macros/generate_schema_name.sql`, four synthetic seed CSVs, `scripts/validate_seed_data.py` (referential + format validation), pytest, a CI workflow that spins up PostgreSQL 16 and runs seed validation → pytest → dbt debug → seed → build → docs generate, Makefile, and four docs (architecture, metric dictionary, release plan, results log).
- **The single highest-value action in the whole portfolio is merging this PR.** It is clean against `main` and matches the frozen acceptance criteria for everything except the items below.
- **Not built yet (per the spec):** merge and tag v0.1.0; the second fact (indicator observations) and `dim_indicator`; snapshots/incremental models with a demonstrated historical change; singular reconciliation tests; the deliberate failure demonstration (bad records proven caught); five-measure SQL reconciliation evidence; Power BI connection; measured results.

## 3. ai-evidence-platform — Project 3

**Description.** RAG evidence platform over approved documents: document registry with versions, licences and checksums; parsing that preserves page/section provenance; compared chunking strategies; PostgreSQL full-text + pgvector hybrid retrieval with permission filtering; structured answers with citation validation; first-class abstention; evaluation harness measuring Recall@k, Hit@k, MRR/nDCG, faithfulness, citation validity, abstention quality, p50/p95 latency and cost per query; FastAPI + Streamlit.

**Current status — approximately 2% built (documentation only).**
- **Merged:** README with the full specification and evidence contract; PR #1 "Prepare v0.1.0 release" (docs-only, merged 11 Dec) added `docs/RELEASE_AND_DEPLOYMENT_PLAN.md`.
- **Not built yet:** everything code-wise — no `src/`, no database schema, no parser, no index, no retrieval, no answer/citation/abstention logic, no evaluation harness, no golden dataset, no API/UI, no tests, no CI. This is the largest net-new build in the portfolio.
- **Useful prior art in your account:** `sdg-rag-system` and `mck-rag-case-study` give you experience to reuse, but the platform must be built fresh to satisfy the stricter evidence contract.

## 4. data-engineering-portfolio-course — course hub

**Description.** The 20-week course: plan, syllabus, shared standards, links to all three project repos.

**Current status — approximately 40% complete.**
- **Merged:** COURSE_PLAN.md v1.0 (approved planning baseline with the full expert-review record and consensus decisions), SYLLABUS.md (20-week roadmap, skill gates A–D, study routine, curated resources), README, PR #1 (merged) added `docs/COURSE_RELEASE_AND_ASSESSMENT_PLAN.md`.
- **Not built yet:** the week-by-week teaching content behind the syllabus table (the syllabus is a one-row-per-week summary; there are no module pages with lessons, exercises or checkpoints), the four gate-assessment instruments with pass standards, shared templates (`engineering-notes.md`, PR template, engineering-notes discipline), starter files for exercises, and the Week 20 portfolio landing page.

---

## Priority ranking (most important and relevant unfinished work)

| Rank | Item | Why now |
|---|---|---|
| 1 | **Merge warehouse PR #1** (analytics-engineering-warehouse) | One click; CI-clean; instantly turns Project 2 from README-only into a tested working warehouse and unlocks its remaining weeks 6–10 work. Also satisfies your requirement that all PRs end up merged. |
| 2 | **Cloud platform AWS build-out** (cloud-data-platform) | Flagship project, largest scheduled share of build time, and the local slice is only useful once S3 → Glue → Athena → dbt-athena → orchestration exist. Everything needed is already specified in its own release plan M1–M7. |
| 3 | **AI evidence platform full build** (ai-evidence-platform) | Scheduled last (weeks 17–20) but it is the biggest net-new codebase; starting its contract/registry/index foundations early de-risks Gate D. |
| 4 | **Course hub teaching content** (data-engineering-portfolio-course) | Continuous work: each module page must exist before its week starts, and the gate instruments are required to pass Gates A–D. |

A dependency-aware execution order, task lists and detailed steps for each project follow in `02-completion-plan.md`; full implementation code for all three projects is in the per-project `CODE_IMPLEMENTATION_GUIDE.md` files; the compact course syllabus is in `04-course-outline.md`.
