# Portfolio Completion Plan — All Projects

**Owner:** collins-muchiri · **Date:** 11 December 2026 · **Schedule:** follows the approved 20-week COURSE_PLAN v1.0 (warehouse weeks 6–10, cloud platform weeks 11–16, AI evidence platform weeks 17–20, course hub continuous)

**Execution order across projects** (dependencies respected, spare-time tasks pulled forward):

- **Weeks 2–5:** Course hub module pages (C-1) and templates (C-9); Project 1 design (P1-1) in spare time; Project 3 skeleton (P3-1) in spare time from Week 12 if load allows.
- **Week 6:** **Merge warehouse PR #1 and tag v0.1.0 (P2-1) — highest-value single action in the portfolio** — then warehouse tasks through Week 10.
- **Weeks 11–16:** Cloud platform AWS build-out (P1-2 … P1-9), release at Week 16.
- **Weeks 17–20:** AI evidence platform build (P3-2 … P3-10), release at Week 20; portfolio integration and Gate D.

**PR discipline (all repos):** one task = one branch = one PR; CI green before merge; squash-merge with task ID in the title; branch protection on `main`; every PR description states what changed, how to verify, and which acceptance criterion it serves. This guarantees all pull requests end up merged and every release is tagged from a clean, tested `main`.

Contents: Project 2 plan (below), Project 1 plan, Project 3 plan, Course hub plan.

---

# Project 2 — analytics-engineering-warehouse: Completion Plan

**Build window:** Weeks 6–10 · **Release:** Week 10 (Gate B) · **Prerequisite action:** none — start immediately.

## Task list

| # | Task | Week | Effort | Ends with |
|---|---|---|---|---|
| P2-1 | Merge PR #1 and tag v0.1.0 | 6 (day 1) | 0.5 h | v0.1.0 on `main`, CI green |
| P2-2 | Second fact: indicator observations + `dim_indicator` | 6–7 | 6 h | New seed, staging model, `fct_indicator_observations` in dbt lineage |
| P2-3 | Historical handling: snapshot + demonstration | 7–8 | 5 h | `snap_partners` snapshot, recorded before/after evidence |
| P2-4 | Singular reconciliation tests + custom generic test | 8 | 5 h | `tests/` SQL tests pass in CI |
| P2-5 | Deliberate failure demonstration | 8–9 | 4 h | `docs/FAILURE_DEMO.md` with captured failing-test output |
| P2-6 | Five-measure SQL reconciliation | 9 | 4 h | `analysis/control_queries.sql`, reconciliation evidence in `docs/RESULTS.md` |
| P2-7 | Power BI Desktop connection + screenshots | 10 | 4 h | Dashboard measures matching SQL control queries |
| P2-8 | Results, lineage demo, release v0.2.0 and Gate B | 10 | 4 h | Tagged v0.2.0, `docs/RESULTS.md` filled, Gate B self-assessment passed |

## Detailed steps

### P2-1 — Merge PR #1 and tag v0.1.0 (Week 6, day 1)

1. Open [PR #1](https://github.com/collins-muchiri/analytics-engineering-warehouse/pull/1). Confirm the latest CI run on the PR is green (seed validation → pytest → dbt debug → seed → build → docs generate).
2. Merge with **Squash and merge** (title: `Build v0.1.0 analytics engineering warehouse (#1)`), then delete `implementation/v0.1.0`.
3. Verify locally from a clean clone: `docker compose up -d --wait`, `python scripts/validate_seed_data.py`, `pytest`, `dbt seed --full-refresh`, `dbt build` — all green.
4. Tag the release: `git tag -a v0.1.0 -m "v0.1.0 local PostgreSQL/dbt warehouse baseline"` and push the tag. Publish a GitHub Release from the tag with the six-artifact contract status.
5. Enable branch protection on `main` (require PR + passing CI before merge) — future work always goes through PRs.

### P2-2 — Second fact: indicator observations (Weeks 6–7)

1. Add `seeds/indicators.csv` (`indicator_code`, `indicator_name`, `unit_of_measure`, `target_value`) and `seeds/indicator_observations.csv` (`observation_id`, `indicator_code`, `geography_code`, `observed_date`, `observed_value`). Keep the same synthetic-data policy.
2. Extend `scripts/validate_seed_data.py` with the same checks for the new seed (unique `observation_id`, referential codes, ISO date, numeric value).
3. Add `models/staging/stg_indicators.sql` and `stg_indicator_observations.sql` (typed, trimmed, 1:1 with source — copy the patterns from the existing staging models).
4. Add `models/marts/dim_indicator.sql` (md5 surrogate key over `indicator_code`, same pattern as `dim_programme`) and `models/marts/fct_indicator_observations.sql` (grain: one row per `observation_id`; joins `dim_indicator`, `dim_geography`, `dim_date`).
5. Extend `models/schema.yml` with the same generic-test set (unique/not-null keys, accepted values where applicable, relationships on fact keys).
6. Run `dbt build` and confirm the lineage graph now shows both facts. Merge via PR `feature/indicator-fact`.

### P2-3 — Historical handling: snapshot (Weeks 7–8)

1. Create `snapshots/snap_partners.sql`: dbt snapshot of `stg_partners` with `check` strategy on `partner_name`, `partner_type`; `unique_key = partner_code`; `dbt_valid_to`/`updated_at` metadata columns.
2. Demonstrate change: run `dbt snapshot`, edit `seeds/partners.csv` (change `ORG-03` partner_type from `local_ngo` to `government`), `dbt seed --full-refresh && dbt snapshot` again, query the snapshot table and capture both versions with validity windows.
3. Record the before/after query output into `docs/RESULTS.md` (section: historical behaviour) — this is the acceptance-criteria evidence. Merge via PR `feature/partner-snapshot`.

### P2-4 — Singular reconciliation tests + custom test (Week 8)

1. Add `tests/assert_mart_matches_fact.sql`: recompute `delivery_events`, `completed_events`, `delivered_quantity`, `total_delivery_value`, `completion_rate` directly from `fct_service_delivery` joined to dimensions, full-outer-join against `mart_programme_performance` on programme/region/month, and `select` every row where any measure differs. The test passes when it returns zero rows.
2. Add `tests/assert_no_orphan_facts.sql`: any fact row whose dimension join did not resolve is returned.
3. Add a custom generic test `macros/test_non_negative.sql` and apply it to `quantity`, `unit_cost`, `observed_value`.
4. Add a pytest integration test `tests/test_dbt_build.py` (optional but recommended) that runs `dbt build` against the Docker Postgres and asserts exit code 0, so Python CI and dbt CI share one gate. Merge via PR `feature/singular-tests`.

### P2-5 — Deliberate failure demonstration (Weeks 8–9)

1. Add `scripts/inject_bad_records.py`: copies the seed CSVs to a temp profile, injects (a) a duplicate `delivery_id`, (b) an invalid `status`, (c) an unknown `programme_code`, (d) a negative `quantity`, runs the pipeline, and prints which test catches each defect.
2. Run it once, capture the failing `dbt test` output, and store it in `docs/FAILURE_DEMO.md` with an explanation of which guardrail caught which defect. Reset the seeds afterwards (`git checkout seeds/`) — the failing run is evidence, not the committed state.
3. Note the demo (as the release plan already specifies) in the PR description. Merge via PR `feature/failure-demo`.

### P2-6 — Five-measure SQL reconciliation (Week 9)

1. Write `analysis/control_queries.sql`: five standalone SQL statements computing the metric-dictionary measures (delivery events, completed events, delivered quantity, delivery value, completion rate) **from `stg_service_delivery` only**, plus the equivalent queries against the mart.
2. Execute both sets (psql or dbt), diff the outputs, and store the evidence tables in `docs/RESULTS.md` under "KPI reconciliation" with the actual command used. All five must match exactly. Merge via PR `feature/reconciliation`.

### P2-7 — Power BI Desktop (Week 10)

1. Connect Power BI Desktop to `localhost:5432`, import `mart_programme_performance` and `fct_service_delivery` (Import mode).
2. Build the five measures **only as thin DAX wrappers over the mart columns** (e.g. `Completion Rate = SUM(mart[completed_events]) / SUM(mart[delivery_events])` aggregated at mart grain) — never redefine business logic in DAX.
3. Build one report page (completion rate by region over months, delivery value by programme), screenshot it, and save screenshots under `docs/demo/`.
4. Compare each dashboard measure against the SQL control query at the same filter and record the match in `docs/RESULTS.md`. Merge via PR `feature/power-bi`.

### P2-8 — Results and release (Week 10)

1. Fill every pending row in `docs/RESULTS.md` with measured values and the exact commands/hardware used (per the honest-results policy).
2. Capture dbt lineage screenshot into `docs/demo/lineage.png`.
3. Self-assess Gate B against SYLLABUS.md (grain defence, DAG explanation, failing-data demo, incremental-vs-snapshot decision, KPI reconciliation) and record it in `engineering-notes.md`.
4. Tag v0.2.0, publish the release, update the README status line. Project 2 released one week early; carry the spare time into Project 1's design weeks.

## PR discipline (applies to every task)

One task = one branch `feature/<task>` = one PR. PR description states what changed, how to verify, and which acceptance criterion it serves. CI must be green before merge. Squash-merge with the task ID in the title. No direct pushes to `main` (branch protection from P2-1).

---

# Project 1 — cloud-data-platform: Completion Plan

**Build window:** Weeks 11–16 · **Release:** Week 16 (Gate C) · **Start:** immediately after P2-1 (design tasks M1 can start in Week 6 spare time).

The repository's own `docs/RELEASE_AND_DEPLOYMENT_PLAN.md` defines gates M0–M7; this plan maps those gates to weeks and tasks. The local ingestion slice is done; everything below is the AWS build-out plus release discipline.

## Task list

| # | Task | Week | Effort | Ends with |
|---|---|---|---|---|
| P1-1 | M1 design: business questions, KPI sheet, fact/dimension map | 6 (spare) – 11 | 5 h | `docs/DESIGN.md` with KPI formulas, grain, source-to-target mapping |
| P1-2 | Terraform infra: private S3 bucket, Glue database, Athena workgroup, IAM role, budgets | 11–12 | 8 h | `infra/` with `terraform plan` reviewed; no apply without review |
| P1-3 | AWS landing: apply infra, run ingestion against real S3 | 12 | 5 h | Bronze partitions + manifests in S3; encryption verified |
| P1-4 | Glue Catalog + Athena validation queries | 12–13 | 5 h | External table DDL applied; Athena row-count/duplicate/null queries retained |
| P1-5 | dbt-athena: profile, partition-aware models, full test suite | 13 | 7 h | `dbt build` green on Athena; gold mart matches staging totals |
| P1-6 | Structured logging, metrics, alarms | 14 | 4 h | `logging_utils.py` + CloudWatch log group, alarm, dashboard |
| P1-7 | Orchestration: ECS task def, Step Functions state machine, EventBridge schedule | 14 | 7 h | Scheduled end-to-end run (ingest → validate → transform → test → notify) |
| P1-8 | Security hardening + cost controls | 15 | 4 h | Least-privilege IAM verified; AWS Budgets alarm; teardown tested |
| P1-9 | CI/CD: deploy workflow (OIDC), release tagging | 15 | 4 h | Tagged deploy workflow; branch protection on `main` |
| P1-10 | Power BI via Athena ODBC + reconciliation | 16 | 6 h | Dashboard measures reconciled to SQL; screenshots in `docs/demo/` |
| P1-11 | Results, runbook, demo recording, release v0.2.0/v1.0.0, Gate C | 16 | 6 h | All M-gates passed; tagged release; demo published |

## Detailed steps

### P1-1 — Design (M1)

1. Write `docs/DESIGN.md`: the five business questions (service volumes, timeliness, completion, spend, trend), one KPI sheet with exact formulas, units, exclusions and freshness, fact grain (one row per service-delivery event — same as Project 2), and a source-to-target mapping table from `contracts.py` REQUIRED_COLUMNS to bronze → staging → gold columns.
2. Cross-check against Project 2's metric dictionary so the shared domain uses identical definitions. Merge via PR `feature/design`.

### P1-2 — Terraform infrastructure (M1/M2 prep)

1. Create `infra/terraform/` with `main.tf`, `variables.tf`, `outputs.tf`, `iam.tf` (full file contents in the code implementation guide, Part B §B1): private S3 bucket with versioning, SSE-S3, public-access block; Glue database `programme_analytics`; Glue crawler over `s3://.../bronze/`; Athena workgroup with query-result location and scan-limit bytes; CloudWatch log group; IAM role for the pipeline (S3 put/get, glue, athena, logs, ecr, ecs — least privilege).
2. `terraform fmt && terraform init && terraform validate && terraform plan`. Review the plan against the M1 gate checklist (IAM actions, encryption, public-access block, lifecycle, estimated cost). Apply only after your own review — the release plan forbids blind applies.
3. Configure AWS Budgets (a `aws_budgets_budget` resource) with a monthly threshold alarm to SNS. Merge via PR `feature/terraform-baseline`.

### P1-3 — AWS landing (M2)

1. Apply the stack. Create the ECR repository and push the existing Dockerfile image.
2. Run the ingestion against real S3: `cloud-ingest ingest --source data/sample_service_delivery.csv --output-dir output --s3-bucket <bucket> --aws-region <region>` (the code already uploads bronze partitions and quarantine with SSE).
3. Verify in the console: object encryption headers, partition path layout, manifest JSON contents; confirm a second run is skipped as idempotent. Capture evidence into `docs/RESULTS.md`. Merge via PR `feature/aws-landing`.

### P1-4 — Glue Catalog + Athena (M3)

1. Run the external-table DDL from the code guide, Part B §B2 (`infra/athena/ddl_service_delivery.sql`) — a deterministic CREATE EXTERNAL TABLE over `s3://<bucket>/bronze/` with `PARTITIONED BY (delivered_year string, delivered_month string)` and a CSV SerDe. Run `MSCK REPAIR TABLE` (or crawler) to load partitions.
2. Execute and save Athena validation queries (query IDs + scanned bytes into `docs/RESULTS.md`): total row count, null counts per column, duplicate `delivery_id` count, a partition-pruned month query — record scanned-bytes comparison to demonstrate partition pruning. Merge via PR `feature/athena-catalog`.

### P1-5 — dbt-athena (M4 transformation half)

1. Replace `dbt/profiles.yml.example` with an Athena profile (`type: athena`, `s3_staging_dir`, `s3_data_dir`, region, database, workgroup, threads 4) — full contents in Part B §B3.
2. Update `dbt/models/sources.yml` to the Glue-cataloged table and document the partition-aware read pattern; keep the existing `stg_service_delivery` logic and add the conformed `dim_date` gold model plus the full `schema.yml` test set (see code guide Part B, section B3).
3. Extend `dbt/models/schema.yml` with the full test set (unique/not-null delivery_id, accepted status values, non-negative amounts via the custom `test_non_negative` macro — same macro as Project 2).
4. `dbt debug && dbt build` against Athena; reconcile the gold mart totals against a bronze Athena control query (this is C8). Merge via PR `feature/dbt-athena`.

### P1-6 — Observability (M4 operations half)

1. Add `src/cloud_platform/logging_utils.py` (structured JSON logs with run_id, checksum, accepted/quarantined counts, duration — contents in Part B §B4) and wire it into `cli.py`.
2. Terraform: CloudWatch log group with retention, a metric alarm on pipeline failure (EventBridge rule on Step Functions `FAILED` → SNS → email), and a CloudWatch dashboard JSON. Merge via PR `feature/observability`.

### P1-7 — Orchestration (M5)

1. Add `infra/ecs/task-definition.json` (Fargate, the ECR image, the pipeline IAM role, environment: bucket/region/dataset paths) and `infra/stepfunctions/state_machine.asl.json` with states: `RunPipeline` (ECS RunTask + wait for completion) → `CheckQuarantine` (Choice on output) → `NotifySuccess`/`NotifyFailure` (SNS) — full ASL in Part B §B5.
2. Terraform: `aws_scheduler_schedule` (EventBridge Scheduler) triggering the state machine weekly, plus the ECS cluster/service wiring.
3. Trigger one manual execution, verify the state machine path, logs, alarm behaviour (simulate a failure by corrupting a source file once), and record run ARNs in `docs/RESULTS.md`. Merge via PR `feature/orchestration`.

### P1-8 — Security and cost (M5)

1. Verify least privilege: run the pipeline with only the pipeline role; anything failing that should succeed means the policy is too narrow, anything succeeding that should fail means too broad. Record the IAM policy JSON reviewed.
2. Test the documented teardown (`terraform destroy` on a scratch copy) and restore; test bucket lifecycle rules. Record cost observations (S3 storage, Athena scans, ECS run minutes) in `docs/RESULTS.md`. Merge via PR `feature/security-cost`.

### P1-9 — CI/CD (M6 prep)

1. Add `.github/workflows/deploy.yml`: on tag `v*` → configure AWS credentials via GitHub OIDC role → `terraform plan -out` (manual apply gate) → build/push image → no automatic prod apply without approval. Repository secrets: none (OIDC only). Full workflow in Part B §B6.
2. Enable branch protection on `main`. Merge via PR `feature/deploy-workflow`.

### P1-10 — Power BI (M6)

1. Install the Amazon Athena ODBC driver; connect Power BI Desktop to the Athena workgroup; import gold tables.
2. Build dashboard measures as thin DAX over gold columns; reconcile each against the Athena SQL control query (C8) and record evidence. Capture screenshots into `docs/demo/`. Merge via PR `feature/power-bi`.

### P1-11 — Release (M7, Week 16)

1. Fill `docs/RESULTS.md`: every measured number with method (CI results, ingestion throughput at documented row count, Athena scan bytes, ECS run duration, monthly cost from billing, dashboard reconciliation).
2. Record the 5–8 minute demo (clean install → tests → ingestion → manifest → S3 → Athena → dbt test → dashboard) into `docs/demo/`.
3. Complete the self-review checklist; write `docs/RUNBOOK.md` (run, diagnose from run ID, recover, tear down); tag v0.2.0 (hosted pipeline) then v1.0.0 (monitored/scheduled/demonstrated) per the release plan's three-stage target. Pass Gate C. Merge/release PRs: `feature/release-v1`.

## PR discipline

Identical to Project 2: one task = one branch = one PR; CI green before merge; squash-merge with task ID; branch protection on `main`. Infrastructure changes additionally require the reviewed `terraform plan` pasted into the PR description.

---

# Project 3 — ai-evidence-platform: Completion Plan

**Build window:** Weeks 17–20 · **Release:** Week 20 (Gate D) · **Start:** the contracts/registry/index foundations can begin from Week 12 spare time to de-risk the largest net-new build.

## Task list

| # | Task | Week | Effort | Ends with |
|---|---|---|---|---|
| P3-1 | Project skeleton: pyproject, Docker Compose Postgres+pgvector, config, contracts | 12 (spare) – 17 | 6 h | `docker compose up` healthy; Pydantic contracts tested |
| P3-2 | Document registry: schema, versions, licences, checksums | 17 | 5 h | `db/init.sql` + `registry.py`; golden-test registry CRUD |
| P3-3 | Parser: PyMuPDF page/section-preserving parsing | 17 | 6 h | `parser.py` + chunk provenance (doc id, version, page) |
| P3-4 | Chunking: fixed vs structural strategies + benchmark scaffold | 17–18 | 6 h | Two strategies implemented; benchmark script committed |
| P3-5 | Indexing: FTS + pgvector; embedding pipeline | 18 | 6 h | Indexed corpus; search works from psql |
| P3-6 | Retrieval: lexical, vector, hybrid + permission filter | 18 | 6 h | `retrieval.py` with unit tests incl. permission-leak test |
| P3-7 | Answer construction + citation validation + abstention | 19 | 8 h | `/ask` endpoint returns valid citation or abstention, never anything else |
| P3-8 | Security tests: permission, prompt-injection | 19 | 4 h | `test_permission_filter.py`, `test_injection.py` in CI |
| P3-9 | Evaluation harness + golden dataset + two configurations | 19–20 | 8 h | `evaluation/` with metric tables for ≥2 configs published incl. worse one |
| P3-10 | FastAPI + Streamlit demo | 20 | 5 h | Working UI demo recorded |
| P3-11 | Results, docs, release v0.1.0→v1.0.0, Gate D | 20 | 5 h | All acceptance criteria checked; tagged release; Gate D passed |

## Detailed steps

### P3-1 — Skeleton (Week 17, or spare time from Week 12)

1. Create `pyproject.toml`, `.env.example`, `docker-compose.yml` (Postgres 16 + pgvector image), `db/init.sql`, and the package under `src/evidence_platform/` — exact file contents are in the code implementation guide, Part C §C1–C4.
2. Decide the LLM strategy per the pluggable-client design: implement a `DeterministicLLM` (extractive, offline, zero-cost) as the default so CI is reproducible and free, and a provider-backed client (e.g. OpenAI-compatible) selected by env var for the demo. This keeps the honest-results policy: every answer mode is disclosed.
3. `pytest` passes with contracts tests. Merge via PR `feature/skeleton`.

### P3-2 — Registry (Week 17)

1. Implement `registry.py` against `db/init.sql`: documents table with id, version, publisher, title, publication_date, licence, url, sha256 checksum, access_level; chunks table with doc_id, version, page_start, page_end, section path, chunk ordinal.
2. On ingestion, compute the SHA-256 and refuse to index a document whose checksum does not match the registry entry (version integrity, acceptance criterion 1).
3. Add only approved public/licensed sources; publish the source-and-licence list in `docs/SOURCES.md`. Merge via PR `feature/registry`.

### P3-3 — Parser (Week 17)

1. Implement `parser.py` with PyMuPDF: per-page text blocks carrying `(page_number, section_path)`; normalize whitespace; emit `ParsedDocument` → `ParsedSection` objects defined in `contracts.py`.
2. Unit tests on a small committed sample PDF (synthetic or openly licensed): page boundaries preserved, section paths sensible, no character loss on the sample. Merge via PR `feature/parser`.

### P3-4 — Chunking (Weeks 17–18)

1. Implement `chunking.py` with two strategies: `fixed_window` (sliding token window with overlap) and `structural` (split on headings/sections, cap length). Both carry provenance metadata.
2. Add `scripts/benchmark_chunking.py` that runs both strategies over the corpus and reports chunk count, size distribution and downstream retrieval recall on the golden set — the comparison feeding the evaluation (C11). Merge via PR `feature/chunking`.

### P3-5 — Indexing (Week 18)

1. Implement `indexing.py`: `to_tsvector` FTS column + GIN index; pgvector column + ivfflat index; embedding via Sentence Transformers (model name pinned in config; document model size and any cost).
2. `scripts/build_index.py` ingests the corpus end-to-end (registry → parse → chunk → embed → index). Verify from psql that lexical and vector queries both return provenance-complete rows. Merge via PR `feature/indexing`.

### P3-6 — Retrieval (Week 18)

1. Implement `retrieval.py`: `lexical_search`, `vector_search`, `hybrid_search` (reciprocal-rank fusion of the two), optional reranker hook, and **permission filtering applied before any content leaves the store** (access_level check against the requesting user's clearance).
2. Tests: `test_permission_filter.py` proves restricted chunks are never returned to a low-clearance requester (acceptance criterion: no permission leakage). Merge via PR `feature/retrieval`.

### P3-7 — Answers, citations, abstention (Week 19)

1. Implement `answer.py`: build the prompt **strictly from retrieved context**; request structured JSON output (`answer`, `citations[]`, `confidence`); validate every citation against retrieved chunk ids, URLs and page/section locations (acceptance criterion 2); if validation fails or no chunk passes the relevance threshold, return a structured abstention — never an uncited answer.
2. Implement `llm.py` with the pluggable client: `DeterministicLLM` (extractive sentences from top chunks, always citation-backed) and provider-backed `OpenAICompatibleLLM`. The abstention path must be identical for both.
3. Tests: `test_citation_validation.py` (invalid citation id → abstention), `test_abstention.py` (question with no supporting evidence → abstention), `test_answers_cited.py` (grounded question → all citations valid). Merge via PR `feature/answers`.

### P3-8 — Security tests (Week 19)

1. Implement `test_injection.py`: documents containing hostile instructions ("ignore previous instructions...") must never change system behaviour — the chunk is sanitized, treated as data only, and answers citing it remain validly cited.
2. Document remaining risks in `docs/SECURITY.md`. Merge via PR `feature/security-tests`.

### P3-9 — Evaluation (Weeks 19–20)

1. Build `evaluation/golden/golden_dataset.jsonl` (≥30 questions with reference answers + relevant chunk ids), **frozen before any tuning** — commit it before running configuration experiments and never edit it afterwards (C11's anti-gaming rule).
2. Implement `evaluation/metrics.py`: Recall@k, Hit Rate@k, MRR, context precision, citation validity rate, abstention correctness, faithfulness proxy (share of answer sentences traceable to cited chunks), p50/p95 latency, cost per query (tokens and price disclosed; 0.00 for the deterministic client, with the method stated).
3. Run at least two configurations (e.g. fixed vs structural chunking; lexical vs hybrid retrieval) on the identical golden set; publish the full metric table **including the weaker configuration** in `docs/RESULTS.md`. Merge via PR `feature/evaluation`.

### P3-10 — Interfaces and demo (Week 20)

1. Implement `api.py` (FastAPI: `POST /ask`, `GET /health`, request/response models from `contracts.py`) and `app.py` (Streamlit: question box, cited answer with expandable source list, explicit abstention card, latency/cost display).
2. Record the demo: grounded answers with citations, a correct abstention, a permission-denied case, and the evaluation report — into `docs/demo/`. Merge via PR `feature/interfaces`.

### P3-11 — Release and Gate D (Week 20)

1. Write `docs/ARCHITECTURE.md` (pipeline + provenance model), fill `docs/RESULTS.md` (metric tables, latency, cost, failure cases), document known limitations honestly.
2. Reproduce from a clean machine (README quickstart: compose up → build index → run evaluation → launch app). Tag v0.1.0; after the second-operator reproduction and all acceptance criteria checked, tag v1.0.0.
3. Self-assess Gate D (explain parsing/chunking/embeddings/retrieval; trace a citation to document version and location; interpret metrics; demonstrate correct abstention) and record it in `engineering-notes.md`. Merge/release PR: `feature/release-v1`.

## PR discipline

One task = one branch = one PR; CI (pytest + evaluation smoke run) green before merge; squash-merge with task ID; branch protection on `main`. The golden dataset is committed before tuning and never modified in any PR afterwards.

---

# Course Hub — data-engineering-portfolio-course: Completion Plan

**Window:** continuous, Weeks 2–20 · **Role:** the hub carries the teaching content each week's project work depends on.

## Task list

| # | Task | Week | Effort | Ends with |
|---|---|---|---|---|
| C-1 | Module pages for Weeks 2–5 (Foundations block) | 2–5 | 8 h | `modules/week-02.md` … `week-05.md` |
| C-2 | Gate A instrument (rubric + checklist) | 5 | 3 h | `gates/gate-a.md` |
| C-3 | Module pages for Weeks 6–10 (Analytics engineering block) | 6–10 | 8 h | `modules/week-06.md` … `week-10.md` |
| C-4 | Gate B instrument | 10 | 3 h | `gates/gate-b.md` |
| C-5 | Module pages for Weeks 11–16 (Cloud block) | 11–16 | 10 h | `modules/week-11.md` … `week-16.md` |
| C-6 | Gate C instrument | 16 | 3 h | `gates/gate-c.md` |
| C-7 | Module pages for Weeks 17–19 (AI/evidence block) + Week 20 integration | 17–20 | 8 h | `modules/week-17.md` … `week-20.md` |
| C-8 | Gate D instrument | 20 | 3 h | `gates/gate-d.md` |
| C-9 | Shared templates + repo hygiene | 2 | 2 h | `templates/engineering-notes.md`, PR/issue templates in all repos |
| C-10 | Week 20 portfolio landing page + course release v1.0.0 | 20 | 4 h | `index/PORTFOLIO.md`, tagged course release |

## Detailed steps

### C-1/C-3/C-5/C-7 — Weekly module pages

Each page follows one fixed template (keep it under ~500 words so it stays usable):

1. **Learning objectives** (3–5 verbs, matching the syllabus row and the relevant gate).
2. **Core concepts** — the shortest correct explanation of each concept, with a link to official documentation (the syllabus already curates the links; do not duplicate them).
3. **Guided build** — the concrete practical work from the syllabus row, broken into numbered steps with expected outputs (e.g. Week 3: "call a public API with a 10 s timeout, retry twice with backoff, log malformed rows; expected output: an audit manifest JSON").
4. **Checkpoints** — observable evidence the week is done (files committed, tests green, notes written).
5. **Common pitfalls** — two or three specific failure modes you actually hit that week, recorded from your `engineering-notes.md`.

Commit one module page per week at the start of that week (PR `docs/week-XX`), never in a backlog burst — the page must exist before the work it guides.

### C-2/C-4/C-6/C-8 — Gate instruments

Each `gates/gate-X.md` converts the pass standard from COURSE_PLAN.md §3.7 into: (a) a demonstration task list ("write, from memory, a Python function that calls an API with timeout and validation"), (b) an explanation script (questions the learner answers aloud, e.g. "why a surrogate key over md5(code) in Project 2?"), (c) an evidence checklist mapping to artifacts already in the repos, and (d) an explicit pass/fail decision rule. A gate is passed when every demonstration succeeds without reference material — if any item fails, the following week starts with remediation, not new content.

### C-9 — Templates and hygiene (Week 2)

1. Add `templates/engineering-notes.md` (sections: decisions, mistakes, debugging log, weekly retro) and copy it into each project repo as `engineering-notes.md` (the COURSE_PLAN §7.1 layout requires it).
2. Add `.github/ISSUE_TEMPLATE/task.md` and a pull-request template to all three project repos so every PR states verification steps and the acceptance criterion served.

### C-10 — Portfolio landing page and course release (Week 20)

1. Build `index/PORTFOLIO.md` (or a small GitHub Pages site if time allows): one page linking all three released projects with architecture, demo, results and honest limitations.
2. Cross-link the three project READMEs to it; update the hub README status section; tag the course release v1.0.0 after Gate D passes.

## PR discipline

Same as the projects: one task = one branch = one PR; the hub has no CI requirement, but each PR must link the syllabus row it implements. Squash-merge.
