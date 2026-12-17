<!--
Template: implementation plan. Copy to docs/05-planning/plans/<PLAN-ID>-<name>.md.
Owner: Project Owner. Gate: Full; checkboxes and evidence are Living (docs/README.md §2). Needs an Approved spec.
IDs: PLAN-<AREA>-<nn> (take it from docs/05-planning/README.md and bump the registry in the same commit); tasks TASK-<AREA>-<plan nn>-<nn>.
Tests cite AC IDs in @DisplayName("AC-<AREA>-<nn>: …") (§7).
New ADRs are listed here with Status: Proposed so the Project Owner accepts each one explicitly.
Mark non-approved content with fact markers (docs/README.md §1). Delete this comment.
-->
# PLAN-<AREA>-<nn>: <Plan name>

| Field | Value |
|---|---|
| Status | Draft |
| Owner | Project Owner |
| Approved | — |
| Updated | YYYY-MM-DD |
| Spec | [<AREA>-<name>](../../02-requirements/features/<AREA>-<name>.md) |
| Issue | <GitHub issue link> |
| ACs satisfied | AC-<AREA>-01, … |
| ADRs | <ADR-nnnn (Proposed / Accepted)> |

## Goal
<What is true when every task is merged.>

## Technical approach (draft)
<Moved from the spec's "Notes for planning", then refined. Name the files, modules and migrations touched.>

## Tasks
One PR per task, referencing the plan's issue. Each task stays within the global change-size limits.

- [ ] **TASK-<AREA>-<nn>-01:** <task>. ACs: AC-<AREA>-01. Tests first.

## Risks
- <risk> — mitigation

## Review
| Reviewer | Finding | Resolution |
|---|---|---|
| <tool> (Reviewer, <skill>), <date> | | |

## Docs affected
<Documents this plan changes, found with the update triggers in docs/README.md §5, or "none" with the reason. Fill it before the plan is marked Implemented.>

- <document> — <what changes>

## Verification evidence
<Per task: the command run, its result, and the PR. Before Implemented: a grep showing each listed AC in a passing test (docs/README.md §7).>

| Task | Command | Result | PR |
|---|---|---|---|
| TASK-<AREA>-<nn>-01 | `./mvnw test` | | |
