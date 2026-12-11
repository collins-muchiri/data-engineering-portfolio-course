# Portfolio Planning Branch — Completion Plans and Course Outline

**Created:** 11 December 2026 · **Branch:** `planning/portfolio-completion-plan` · **Status:** planning documents only — no runtime code changes on this branch.

This branch carries the deliverables produced from the full portfolio assessment of 11 December 2026. Apply the plans via feature branches and PRs against `main`, following the PR discipline defined in `02-completion-plan.md`.

## Contents

| File | What it contains |
|---|---|
| `01-project-overview.md` | Assessment of all four repositories: current state, what exists, what is missing, priority ranking |
| `02-completion-plan.md` | Task lists with detailed steps for every project, mapped to the 20-week course schedule (Project 2 weeks 6–10, Project 1 weeks 11–16, Project 3 weeks 17–20, course hub continuous), PR discipline and release gates |
| `04-course-outline.md` | Compact 20-week course syllabus for beginner-to-intermediate learners (companion to COURSE_PLAN.md and SYLLABUS.md) |

The line-level code implementation guide covering all three projects is delivered as `CODE_IMPLEMENTATION_GUIDE.md` on each project repository's `planning/completion-plan` branch.

## Immediate next actions (in order)

1. **analytics-engineering-warehouse — merge PR #1** ("Build v0.1.0") and tag v0.1.0. The PR is CI-clean and implements the full warehouse baseline; it is the single highest-value action in the portfolio (plan task P2-1).
2. **cloud-data-platform — AWS build-out** per plan tasks P1-2 … P1-11, starting with the Terraform baseline (`infra/terraform/`).
3. **ai-evidence-platform — skeleton and foundations** per plan tasks P3-1 onwards; start the contracts/registry/index foundations early to de-risk Gate D.
4. **Course hub — weekly module pages** (plan tasks C-1, C-9) so teaching content exists before each week begins.

## Status snapshot (11 December 2026)

| Repository | State | Next gate |
|---|---|---|
| cloud-data-platform | ~15% built — local ingestion slice done, AWS side not started | Week 16, Gate C |
| analytics-engineering-warehouse | ~45% — full v0.1.0 implementation sits in unmerged PR #1 | Week 10, Gate B |
| ai-evidence-platform | ~2% — specification and release plan only | Week 20, Gate D |
| data-engineering-portfolio-course | ~40% — plan and syllabus approved, weekly module pages missing | Week 20, portfolio release |
