# MerchantHub — Agent Instructions

Status: In Review · Version: v6 · Updated: 2026-12-20

Shared entry point for every AI coding agent. Codex reads this file natively; Claude Code imports it from `CLAUDE.md`. Tool-specific additions live only in `CLAUDE.md` (Claude Code) and `.codex/config.toml` (Codex). Document rules live in `docs/README.md`. If another instruction contradicts this file, stop and ask.

## 1. Project
- **Domain:** Multi-tenant B2B SaaS for SME retailers: catalog and stock, storefront orders, customer records. Scope and non-goals: `docs/01-product/PRD.md` §5.
- **Nature:** University portfolio project that simulates an enterprise SaaS. **Not production-ready.** Limits: `docs/00-foundation/constraints.md`.
- **Scope:** Backend and frontend; current progress is in `docs/07-progress/status.md`.
- **Stack:** Java, Spring Boot, Maven, PostgreSQL; single backend module in `server/`. Dependency versions: `server/pom.xml`. Frontend stack and repo layout: decided by ADRs.
- **Goal:** owned by `docs/01-product/PRD.md`. Do not infer product goals from this file.
- **Current phase:** see `docs/07-progress/status.md`.

## 2. Context loading
Read only what the task needs.
1. Always: this file and `docs/07-progress/status.md` (owner, review base, next action). In a session that did not create the branch state, run the recovery check in `docs/06-engineering/agent-collaboration.md` §9 before writing. Read the latest handoff only if `status.md` links one for the current task; it is history, and `status.md` wins on any conflict.
2. Then by task type:
   - docs work: `docs/README.md`
   - feature work: the feature spec, the architecture docs and ADRs it links, the plan
   - bug fix: the feature spec and its tests
   - work involving another agent (handoff, review, parallel work): `docs/06-engineering/agent-collaboration.md`; in Orchestrated Mode also `docs/06-engineering/agent-orchestration.md`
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
| Frontend | Location set by ADR. |

## 4. Hard limits
- **Branches:** work on a topic branch created from `develop`. Never commit to `develop` or `main` directly. Branches merge into `develop` by squash merge; the Project Owner performs the merge.
- **Commits:** one commit per reviewable unit: the Draft commit, then one "address review" commit per review round. `status.md` and any handoff change go in the same commit as the work; on a claimed parallel branch, see `docs/06-engineering/agent-collaboration.md` §4.
- **Authorization:** within an explicitly assigned task, perform routine checks, collect evidence and correct in-scope findings without asking again. A local commit requires explicit authorization covering it. Never infer authorization to push, write to GitHub, merge, deploy, delete files, change dependencies or expand permissions.
- **Plan first:** plan multi-file work. Application code requires an Approved plan except the bounded cases in `docs/README.md` §8. Route every change by type there.
- **Size:** count added and deleted lines, including new files. Per session: bug fixes at most 50 changed lines; features and docs-only revisions at most 300. A file may have at most 500 lines. Stop before exceeding a limit; never split work to evade it. Refactor-specific numeric limits are undecided; escalate ambiguous boundaries.
- **Gates:** an agent never moves its own work past Draft or In Review, or an ADR past Proposed (`docs/README.md` §2).
- **Scope control:** one concern per reviewable unit. Out-of-scope findings go to a question list or a proposed GitHub issue, never into the diff. No refactoring outside the task.
- **Human review first:** any change to authentication, authorization, tenant isolation, password or token handling, destructive migrations, payments/money, middleware or production configuration.
- **Tenant isolation:** never weaken it. The mechanism is set by an ADR.
- **Secrets and local data:** never read, print or commit `.env` files or credentials. Never commit local data directories, private tool state or machine-specific configuration. The repo is public; secrets come from environment variables (constraint C13).
- **Safety mechanisms:** never bypass hooks, sandboxes, permission rules or database auto-configuration; never force-push or rewrite shared history. Protect local data.
- **Unverifiable work:** say what could not be verified, why, and what remains uncertain.
- **Effort estimates:** never write hour or effort estimates into docs, code or commit messages. Report them in the chat response only. The budget in constraint C2 is a constraint, not an estimate.

## 5. Build, test and run
Run every command from `server/`. Docker must be running: the tests start PostgreSQL through Testcontainers.
- **Test:** `./mvnw test` · single test: `./mvnw test -Dtest=Class#method`
- **Build:** `./mvnw package` (runs the tests).
- **Local run:** `./mvnw spring-boot:test-run` (through `TestServerApplication`, using Testcontainers). Check datasource configuration before using `spring-boot:run`.
- **Docs:** there is no verification command. Say so; never claim a check passed.

## 6. Engineering conventions
Coding, API, database, error-handling, logging and security conventions are owned by the documents listed in `docs/README.md` §4 (`docs/03-architecture/`, `docs/06-engineering/`). Each is created when its trigger occurs. Until it exists, that convention is undecided: follow the relevant ADR, or stop and ask. Never import conventions from other projects or from memory.

Already fixed:
- **Database:** PostgreSQL; tests use Testcontainers. Schema changes go through Flyway only; inspect `server/src/main/resources/db/migration/` if present for migration state. Timezone: TBD by ADR.
- **Tests:** test-driven. Tests cite AC IDs in `@DisplayName("AC-<AREA>-<nn>: …")` (`docs/README.md` §7).
- **Dependencies:** the backend stack is fixed by constraint C8. A dependency change follows `docs/README.md` §8 (issue; ADR if it changes an architecture decision). Check current library docs; never trust memory for Spring Boot 4.
- **Commits:** Conventional Commits, as in the git history (`docs:`, `docs(editorial):`, `feat:`, `chore:`).

## 7. Workflow
`docs/README.md` §8 owns the document state at each stage. Use Superpowers skills when available; otherwise follow the stage's output and gate by hand. Never invent a parallel process.

Manual fallback: discover requirements and record open questions in the spec; plan multi-file changes as scoped tasks with dependencies and verification; review independently against requirements and the docs checklist; run required checks and record commands, results and gaps; hand off using the template with owner, scope, evidence and next stop. For bugs, reproduce and identify the cause; where tests exist, demonstrate the expected failure, implement the smallest fix and verify it. Stop if a mandatory check or independent review is unavailable.

| Stage | Skill | Output |
|---|---|---|
| Discovery | `brainstorming` | Spec at `docs/02-requirements/features/<AREA>-<name>.md` (register the AREA code first) |
| Spec review | brainstorming builder check, then `requesting-code-review` or `cross-review` by the other agent, with the docs checklist in `docs/README.md` §2 | Findings in the spec's Review section |
| Planning | `writing-plans` | Plan at `docs/05-planning/plans/<PLAN-ID>-<name>.md` (PLAN-ID from `docs/05-planning/README.md`); new ADRs `Proposed` |
| Plan review | `requesting-code-review` or `cross-review` by the other agent, on the plan and its ADRs | Findings in the Review section of the document they concern (plan or ADR) |
| Implementation | `test-driven-development`; `executing-plans` or `subagent-driven-development`; `using-git-worktrees` | Code and tests |
| Verification | `verification-before-completion`, plus the AC check in `docs/README.md` §7 | Evidence per `docs/README.md` §8 |
| Code review | tool-specific review (`CLAUDE.md`), or `cross-review` by the other agent; findings handled with `receiving-code-review` | Findings per `docs/06-engineering/agent-collaboration.md` §6 |
| Handoff | `handoff`, only in the cases in `docs/06-engineering/agent-collaboration.md` §8 | Note in `docs/07-progress/handoffs/` |
| Finish | `finishing-a-development-branch` | The Project Owner squash-merges into `develop` |

- These output paths override skill defaults. Never write to `docs/superpowers/`.
- Spec vs plan boundaries and ADR rules: `docs/README.md` §5 and §8.
- Review findings: escalate Critical findings; verify and independently re-review Important fixes; batch and verify Minor fixes. Verify each finding, push back when wrong, and refer missing decisions to the Project Owner. Record findings and resolutions labelled by reviewer per `docs/README.md` §§2, 8.
- **Backlog:** GitHub Issues and Projects in `nhatkhanhisme/MerchantHub`. One issue per plan; tasks are plan checkboxes; one PR per task, referencing the plan's issue.

## 8. Working with another agent
Claude Code, Codex and other assigned agents share this repo. The Project Owner, or in Orchestrated Mode an orchestrator within its grants, assigns a role (Planner, Implementer, Reviewer, Tester) per task; no role is tied to a tool. Everything the next agent needs passes through git-tracked files.
- **Modes.** Direct Mode is the default and a complete workflow: the Project Owner assigns and relays, and agents do not talk to each other directly. Orchestrated Mode applies to a task only while every activation condition in `docs/06-engineering/agent-orchestration.md` §2 holds; an approved protocol or an available tool authorizes nothing by itself.
- **One writer per branch.** Writing changes hands only when the assignment says so, by setting Writer in `status.md` or changing a parallel claim, never Owner.
- Task Owner, writer and reviewer are different things. A reviewer starts from the Reviewer line and Review base in `status.md`, does not commit, and never moves write ownership.
- Write a handoff or review record only as `docs/06-engineering/agent-collaboration.md` §8 says (a transfer of writing, an unfinished session, or a rule-document review), using `handoff` if available or the manual fallback in §7. Otherwise `status.md` is the record. Review another agent's work independently using `cross-review` if available or the manual fallback.
- Full protocol: `docs/06-engineering/agent-collaboration.md`; Orchestrated Mode: `docs/06-engineering/agent-orchestration.md`.

## 9. Definition of Done
- Acceptance criteria met and covered by passing tests (`./mvnw test`), or "docs only, no verification command" stated.
- Review done; every finding resolved or answered.
- Docs sync: the docs the change affects (update triggers in `docs/README.md` §5) are updated, or "none affected" is stated; `status.md` updated.
- No secrets, no out-of-scope changes, no unapproved commit or push.
- Session ends with unfinished work: a handoff exists and `status.md` links it (on a claimed parallel branch, once the main-checkout writer records it: `docs/06-engineering/agent-collaboration.md` §4).

## 10. Continuity
- Project facts live in `docs/`, never only in an agent's private memory or chat history.
- **Worklog:** one manual report per meaningful outcome in `docs/worklog/`, explaining it for the Project Owner. It links authoritative sources, never replaces them and is not an approval. Rules: `docs/06-engineering/agent-collaboration.md` §10.
- Durable knowledge: specs, plans, ADRs, conventions (git). Current snapshot: `docs/07-progress/status.md`. Session narrative: handoffs. Nothing else holds task state.
- **Language:** all docs, filenames and directory names are in English.

### Communication and privacy
- Address the user directly without using their personal name. Use **Project Owner** for the human approver and **Task Owner** for the agent responsible for the current task. Task ownership grants no approval rights.
- In all agent communications and newly produced content, including chat responses, task assignments, worker results, documents, notes, reviews, handoffs and examples, identify contributors by tool and role. Use repository-relative paths. Omit personal names, private email addresses, local usernames, machine-specific paths, chat transcripts and sensitive logs.
- Preserve technical identifiers, licenses, authorship and historical records. Attribute approval to the Project Owner only after an explicit decision.

## 11. Navigation
- Document rules and full tree: `docs/README.md`
- Where work stands: `docs/07-progress/status.md`, then the latest handoff if it links one · Outcome reports: `docs/worklog/INDEX.md`
- Constraints: `docs/00-foundation/constraints.md` · Product: `docs/01-product/PRD.md` · Requirements: `docs/02-requirements/`
- Architecture and ADRs: `docs/03-architecture/` · Plans: `docs/05-planning/plans/` · Conventions: `docs/06-engineering/`
- Templates: `docs/_templates/` · Unplaced proposals: `docs/_drafts/` · Shared skills: `.agents/skills/`

Most of these files are created on demand: `docs/README.md` §4 lists each trigger. A missing file means its trigger has not occurred; never create an empty placeholder.
