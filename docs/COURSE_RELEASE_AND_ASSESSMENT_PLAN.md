# Data Engineering Portfolio Course: Release and Assessment Plan

## Purpose
Make the course a skills programme that produces independently built engineering evidence, not a sequence of AI-generated code exercises. Learners must explain, implement, test, debug and reproduce each system themselves.

## Learning contract
For every module the learner submits: (1) a short concept explanation in their own words, (2) a small implementation written or materially modified by the learner, (3) tests including one deliberate failure, (4) a debugging note, (5) a reproducible command sequence, and (6) a short demonstration. AI may explain, review and suggest; it cannot be the sole author of assessed work.

## Milestones
1. **Foundation check:** Git, terminal, Python environment, SQL and HTTP fundamentals.
2. **Data ingestion:** write parsers and validators; explain schema contracts, idempotency and quarantine.
3. **Warehouse:** model fact grain and dimensions; write SQL manually before using dbt; reconcile metrics.
4. **Cloud platform:** explain IAM, object storage, partitions, catalogues, query costs and orchestration; review Terraform plan before applying.
5. **Evidence AI:** implement retrieval and citation checks; evaluate relevance; test abstention and security boundaries.
6. **Capstone:** independently clone, configure, build, test and demo the three projects; submit a technical decision record and measured results.

## Assessment rubric
- Correctness and data reasoning: 25%
- Testing, debugging and quality: 20%
- Reproducibility and operations: 20%
- Architecture and trade-off explanation: 15%
- Security, privacy and responsible handling: 10%
- Communication and demonstration: 10%

Pass gate: at least 70% overall and no critical failure in security, data correctness or reproducibility. A learner who cannot explain a key query, test or design decision must redo that assessment.

## Required practical evidence
For each project, include a clean-clone run log, environment versions, test report, architecture/lineage diagram, one failed test and its fix, measured runtime on a stated dataset, limitations and a 5-minute demo. Cloud resources must be destroyed after labs and cost evidence retained.

## Instructor/AI use
Use AI as a tutor: ask for hints, code review, debugging explanations and quiz questions. Before accepting generated code, predict its behaviour, write at least one test, run it, inspect the diff and explain the design. Never paste secrets, personal data or confidential employer documents into prompts.

## Release decision
Publish a module only when its instructions work from a clean environment, links resolve, expected outputs are checked, exercises have solutions or marking criteria, and the learner can complete the task without hidden credentials.
