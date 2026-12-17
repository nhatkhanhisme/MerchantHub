# MerchantHub — Agent Instructions

Status: In Review · Version: v2 · Updated: 2026-12-17

Shared entry point for every AI coding agent. Codex reads this file natively; Claude Code imports it from `CLAUDE.md`. Tool-specific additions live only in `CLAUDE.md` (Claude Code) and `.codex/config.toml` (Codex). Document rules live in `docs/README.md`. If another instruction contradicts this file, stop and ask.

## 1. Project
- **Domain:** Multi-tenant B2B SaaS for SME retailers: catalog and stock, storefront orders, customer records. Scope and non-goals: `docs/01-product/PRD.md` §5.
- **Nature:** University portfolio project that simulates an enterprise SaaS. **Not production-ready.** Limits: `docs/00-foundation/constraints.md`.
- **Scope:** Backend and frontend. Only the backend skeleton exists. The frontend has not started.
- **Stack (verified in the repo):** Java 21, Spring Boot 4.0.7, Maven, single module in `server/`, base package `com.merchanthub.server`. Starters: Web MVC, Data JPA, Flyway, Security, Validation, Actuator; springdoc-openapi 3.0.2; Lombok. Database: PostgreSQL. Frontend stack and repo layout: decided by ADRs.
- **Goal:** owned by `docs/01-product/PRD.md`. Do not infer product goals from this file.
- **Current phase:** foundation and pre-implementation planning. No feature code and no application code.

## 2. Context loading
Read only what the task needs.
1. Always: this file and `docs/07-progress/status.md` (owner, review base, next action). Read the latest handoff only if `status.md` links one for the current task; it is history, and `status.md` wins on any conflict.
2. Then by task type:
   - docs work: `docs/README.md`
   - feature work: the feature spec, the architecture docs and ADRs it links, the plan
   - bug fix: the feature spec and its tests
   - work involving another agent (handoff, review, parallel work): `docs/06-engineering/agent-collaboration.md`
3. Never scan the whole repo. Skip generated and IDE files (`server/target/`, `.idea/`, `.vscode/`).

- **Conflicts:** Approved beats Draft. A superseding ADR wins. Any other conflict: stop and ask.
- **Missing requirements:** stop, add the item to the spec's "Open questions", and ask. Never fill a gap with a guess.

## 3. Ownership zones
The Project Owner is responsible for every zone and is the sole approver.

| Zone | Rule |
|---|---|
| `server/**` | `./mvnw test` passes (Docker running) before any commit that touches it. |
| `server/src/main/resources/db/migration` | Flyway migrations only. Destructive SQL needs the Project Owner's approval. |
| `docs/**`, `AGENTS.md`, `CLAUDE.md` | Rules in `docs/README.md`. |
| `.agents/skills/` | Shared agent skills. Edit them here, never through the `.claude/skills/` symlinks. |
| `.claude/settings.json`, `.codex/config.toml` | Shared tool policy. Changes need the Project Owner's approval. |
| Frontend | Not started. Location set by ADR. |

## 4. Hard limits
- **Branches:** work on a topic branch created from `develop`. Never commit to `develop` or `main` directly. Branches merge into `develop` by squash merge; the Project Owner performs the merge.
- **Commits:** one commit per reviewable unit: the Draft commit, then one "address review" commit per review round. `status.md` and any handoff change go in the same commit as the work.
- **Ask the Project Owner first:** commit, push, merge, deploy, delete files, create/edit/close GitHub issues or PRs, add or upgrade a dependency.
- **Plan first:** no application code without an Approved plan. Route every change by type: `docs/README.md` §8.
- **Gates:** an agent never moves its own work past Draft or In Review, or an ADR past Proposed (`docs/README.md` §2).
- **Scope control:** one concern per reviewable unit. Out-of-scope findings go to a question list or a proposed GitHub issue, never into the diff. No refactoring outside the task.
- **Human review first:** any change to authentication, authorization, tenant isolation, password or token handling, destructive migrations, or payments/money.
- **Tenant isolation:** never weaken it. The mechanism is set by an ADR.
- **Secrets:** never read, print or commit `.env` files or credentials. The repo is public; secrets come from environment variables (constraint C13).
- **Safety mechanisms:** never disable hooks, sandboxes, permission rules or database auto-configuration to make something pass.
- **Unverifiable work:** say what could not be verified, why, and what remains uncertain.
- **Effort estimates:** never write hour or effort estimates into docs, code or commit messages. Report them in the chat response only. The budget in constraint C2 is a constraint, not an estimate.

## 5. Build, test and run
Run every command from `server/`. Docker must be running: the tests start PostgreSQL through Testcontainers. No deployment target exists yet.
- **Test:** `./mvnw test` · single test: `./mvnw test -Dtest=Class#method`
- **Build:** `./mvnw package` (runs the tests).
- **Local run:** `./mvnw spring-boot:test-run` (through `TestServerApplication`). Not `spring-boot:run`: no datasource is configured.
- **Docs:** there is no verification command. Say so; never claim a check passed.

## 6. Engineering conventions
Coding, API, database, error-handling, logging and security conventions are owned by the documents listed in `docs/README.md` §4 (`docs/03-architecture/`, `docs/06-engineering/`). Each is created when its trigger occurs. Until it exists, that convention is undecided: follow the relevant ADR, or stop and ask. Never import conventions from other projects or from memory.

Already fixed:
- **Database:** PostgreSQL; tests use a Testcontainers `postgres:18` container. Schema changes go through Flyway only (0 migrations so far). `application.yaml` has no datasource. Timezone: TBD by ADR.
- **Tests:** test-driven. Tests cite AC IDs in `@DisplayName("AC-<AREA>-<nn>: …")` (`docs/README.md` §7).
- **Dependencies:** the backend stack is fixed by constraint C8. A dependency change follows `docs/README.md` §8 (issue; ADR if it changes an architecture decision). Check current library docs; never trust memory for Spring Boot 4.
- **Commits:** Conventional Commits, as in the git history (`docs:`, `docs(editorial):`, `feat:`, `chore:`).

## 7. Workflow
`docs/README.md` §8 owns the document state at each stage. The harness is the Superpowers skill set; if a tool lacks a skill, follow the stage's output and gate by hand. Never invent a parallel process.

| Stage | Skill | Output |
|---|---|---|
| Discovery | `brainstorming` | Spec at `docs/02-requirements/features/<AREA>-<name>.md` (register the AREA code first) |
| Spec review | brainstorming builder check, then `requesting-code-review` or `cross-review` by the other agent, with the docs checklist in `docs/README.md` §2 | Findings in the spec's Review section |
| Planning | `writing-plans` | Plan at `docs/05-planning/plans/<PLAN-ID>-<name>.md` (PLAN-ID from `docs/05-planning/README.md`); new ADRs `Proposed` |
| Plan review | `requesting-code-review` or `cross-review` by the other agent, on the plan and its ADRs | Findings in the Review section of the document they concern (plan or ADR) |
| Implementation | `test-driven-development`; `executing-plans` or `subagent-driven-development`; `using-git-worktrees` | Code and tests |
| Verification | `verification-before-completion`, plus the AC check in `docs/README.md` §7 | Evidence in the plan |
| Code review | tool-specific review (`CLAUDE.md`), or `cross-review` by the other agent; findings handled with `receiving-code-review` | Findings in the plan's Review section |
| Handoff | `handoff`, only when switching tools or ending a session with unfinished work | Note in `docs/07-progress/handoffs/` |
| Finish | `finishing-a-development-branch` | The Project Owner squash-merges into `develop` |

- These output paths override skill defaults. Never write to `docs/superpowers/`.
- Spec vs plan boundaries and ADR rules: `docs/README.md` §5 and §8.
- Review findings: verify each one, push back when wrong, and record findings and their resolution in the Review section of the document they concern, labelled by reviewer. Rule documents have no Review section: `docs/README.md` §2.
- **Backlog:** GitHub Issues and Projects in `nhatkhanhisme/MerchantHub`. One issue per plan; tasks are plan checkboxes; one PR per task, referencing the plan's issue.

## 8. Working with another agent
Claude Code and Codex share this repo. The Project Owner assigns a role (Planner, Implementer, Reviewer, Tester) per task; no role is tied to a tool. Agents do not talk to each other directly: everything passes through git-tracked files, relayed by the Project Owner.
- **One writer per branch.** The writer owns the task until it hands off.
- Hand off with the `handoff` skill only when switching tools or ending a session with unfinished work. Within a review loop, update the Owner line in `status.md` instead. Review another agent's work with the `cross-review` skill.
- Full protocol: `docs/06-engineering/agent-collaboration.md`.

## 9. Definition of Done
- Acceptance criteria met and covered by passing tests (`./mvnw test`), or "docs only, no verification command" stated.
- Review done; every finding resolved or answered.
- Docs sync: the docs the change affects (update triggers in `docs/README.md` §5) are updated, or "none affected" is stated; `status.md` updated.
- No secrets, no out-of-scope changes, no unapproved commit or push.
- Session ends with unfinished work: a handoff exists and `status.md` links it.

## 10. Continuity
- Project facts live in `docs/`, never only in an agent's private memory or chat history.
- Durable knowledge: specs, plans, ADRs, conventions (git). Current snapshot: `docs/07-progress/status.md`. Session narrative: handoffs. Nothing else holds task state.
- **Language:** all docs, filenames and directory names are in English.

### Communication and privacy
- Address the user directly without using their personal name. Use **Project Owner** for the human approver and **Task Owner** for the agent responsible for the current task. Task ownership grants no approval rights.
- In all agent communications and newly produced content, including chat responses, task assignments, worker results, documents, notes, reviews, handoffs and examples, identify contributors by tool and role. Use repository-relative paths. Omit personal names, private email addresses, local usernames, machine-specific paths, chat transcripts and sensitive logs.
- Preserve technical identifiers, licenses, authorship and historical records. Attribute approval to the Project Owner only after an explicit decision.

## 11. Navigation
- Document rules and full tree: `docs/README.md`
- Where work stands: `docs/07-progress/status.md`, then the latest handoff if it links one
- Constraints: `docs/00-foundation/constraints.md` · Product: `docs/01-product/PRD.md` · Requirements: `docs/02-requirements/`
- Architecture and ADRs: `docs/03-architecture/` · Plans: `docs/05-planning/plans/` · Conventions: `docs/06-engineering/`
- Templates: `docs/_templates/` · Unplaced proposals: `docs/_drafts/` · Shared skills: `.agents/skills/`

Most of these files are created on demand: `docs/README.md` §4 lists each trigger. A missing file means its trigger has not occurred; never create an empty placeholder.
