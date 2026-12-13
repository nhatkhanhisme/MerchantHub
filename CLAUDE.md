# MerchantHub — Claude Code Master Context

Status: Draft · Version: v0 · Updated: 2026-12-13

Global rules (change-size limits, commits, verification, secret hygiene) live in `~/.claude/CLAUDE.md`. This file adds project rules only.

## 1. Platform & Mission
- **Domain:** Multi-tenant B2B SaaS for SME retailers: catalog/inventory, orders, chat, AI-assisted marketing.
- **Nature:** University portfolio project that simulates an enterprise SaaS. **Not production-ready.**
- **Scope:** Backend and frontend. Only the backend skeleton exists. The frontend has not started.
- **Tech Stack (verified in the repo):**
    - **Backend:** Java 21, Spring Boot 4.0.7, Maven, single module in `server/`, base package `com.merchanthub.server`.
    - **Starters:** Web MVC, Data JPA, Flyway, Security, Validation, Actuator; springdoc-openapi 3.0.2; Lombok.
    - **Database:** PostgreSQL (see §9).
    - **Frontend:** not started. Stack and repo layout are undecided and will be set by ADRs.
- **Goal:** Owned by the PRD, which is not written yet. Do not infer product goals from this file.
- **Current phase:** Foundation and pre-implementation planning. No feature code and no application code.

## 2. Ownership Matrix (Zero-Overlap Rules)
Solo project. Khanh owns every zone and is the only approver.

| Zone | Primary Owner | Mandatory Workflow |
|------|---------------|-------------------|
| `server/**` | Khanh | `./mvnw test` passes (Docker running) before any commit that touches it. |
| `server/src/main/resources/db/migration` | Khanh | Flyway migrations only. Destructive SQL needs Khanh's approval. |
| `docs/**`, `CLAUDE.md` | Khanh | Documentation rules in §8. |
| Frontend | Khanh | Not started. Location undecided. |
| `.claude/` | Khanh | Git-ignored and personal. Nothing committed may depend on it. |

## 3. The "Harness" — Execution Hard-Limits
- **Global limits:** Change size, file size, commit and verification rules come from `~/.claude/CLAUDE.md`. They are not restated here.
- **Branches:** Work on a topic branch created from `develop`. Never commit to `develop` or `main` directly. Never push.
- **Plan first:** No application code without an Approved implementation plan.
- **Approval gates (Khanh only):** feature spec → Approved; implementation plan → Approved; ADR Proposed → Accepted; any external action (GitHub issues, pushes, pull requests).
- **No self-approval:** An agent never moves its own work past Draft or In Review.
- **Scope control:** One concern per commit. Out-of-scope findings go to a question list or a proposed GitHub issue, never into the diff.
- **Missing requirements:** Stop and ask. Never fill a gap with a guess.
- **Unverifiable work:** Say what could not be verified, why, and what remains uncertain.

## 4. Local Build, Test & Run
No deployment target exists yet. Run every command from `server/`.
- **Build:** `./mvnw package` (runs the tests, so Docker is required).
- **Test:** `./mvnw test`. Docker must be running: `ServerApplicationTests` starts PostgreSQL through Testcontainers.
- **Single test:** `./mvnw test -Dtest=Class#method`
- **Local run:** `./mvnw spring-boot:test-run` starts the app through `TestServerApplication` with a Testcontainers PostgreSQL.
- **Never** disable database auto-configuration to make tests pass.

## 5. Data & Machine Learning Discipline
Not applicable until the PRD and ADRs exist.

## 6. Environment & Security Hygiene
- **Secrets and `.env`:** Global rules apply. pre-tool-guard blocks staging `.env` files.
- **Human-in-the-loop boundaries:** Khanh reviews before any change to authentication, authorization, tenant isolation, password or token handling, destructive migrations, or payments/money (when introduced).
- **Tenant isolation:** Never weaken it. The mechanism will be set by an ADR.
- **Hooks:** Never set `disableAllHooks` in project settings. It would turn off the global pre-tool-guard.

## 7. Subagent Orchestration & Workflow
Use these harness tools. Do not invent a parallel process.

| Stage | Tool | Output |
|-------|------|--------|
| Discovery | `brainstorming`; Context7 for library docs (never trust memory for Spring Boot 4); Firecrawl for research; GitNexus once code exists | Feature spec (Draft) |
| Spec review | 1. brainstorming builder check: feasibility, completeness. 2. `sonnet-reviewer`: missing requirements, wrong assumptions, edge cases, design flaws | Findings in the spec's Review section, labelled by reviewer |
| Planning | `writing-plans` | Implementation plan (Draft) |
| Plan review | `sonnet-reviewer`, then Khanh | Findings in the plan's Review section |
| Approval | Khanh | Status → Approved |
| Implementation | `test-driven-development`; `subagent-driven-development` or `executing-plans`; `using-git-worktrees` | Code and tests |
| Verification | `verification-before-completion` against the plan's acceptance criteria | Evidence in the plan |
| Code review | Built-in `/code-review`; `requesting-code-review`, `receiving-code-review` | Fixes |
| Docs sync | Rule in §8 | Updated docs |
| Finish | `finishing-a-development-branch` | — |
| Handoff | Rule in §8 | Handoff note |

- **Code review:** Check that the built-in `/code-review` is available before invoking it. If it is not, say so. Never skip review silently.
- **`/retro`:** Do not run it. Ignore the Stop hook's `/retro` suggestion until the skill is fixed in sample-agents.
- **Backlog:** GitHub Issues, with GitHub Projects for Kanban. Creating, editing or closing an issue is an external action: propose it and wait for approval.
- **Output paths (v0):** Specs and plans from Superpowers go to `docs/_drafts/`. Never to `docs/superpowers/`.

## 8. Memory, Continuity & Documentation Rules
- **Language:** All docs, filenames and directory names are in English.
- **Lifecycle:** Draft → In Review → Approved → Implemented → Deprecated / Superseded. Everything an agent writes starts as Draft.
- **Fact markers:** Label content as verified fact, assumption, proposal or approved decision.
- **File names:** ID-based, no dates: `<AREA>-<name>.md`, `<PLAN-ID>-<name>.md`, `ADR-nnnn-<title>.md`. Dates go in each file's metadata block.
- **IDs:** `<TYPE>-<AREA>-<nn>` (e.g. `FR-ORD-01`, `AC-ORD-03`, `PLAN-ORD-01`); ADRs as `ADR-0001`. Plans list the AC IDs they satisfy. Tests cite AC IDs in `@DisplayName`.
- **Single owner:** Each kind of information lives in one document. Others link to it.
- **Conflicts:** Approved beats Draft. A superseding ADR wins. Any other conflict: stop and ask.
- **Docs sync:** Before claiming a task done, list the docs the change affects, then update them or state why none are affected.
- **Handoff:** At the end of a session with unfinished work, write a handoff note. Until v1 sets its location, use `docs/_drafts/`.
- **Memory:** Claude's persistent memory holds preferences and decisions about working style. Project facts belong in `docs/`.

## 9. Database & Timezone Rules
- **Database (verified):** PostgreSQL. Tests use a Testcontainers `postgres:18` container, the newest major Flyway has verified. Revisit when the hosting ADR exists.
- **Schema:** Changes go through Flyway only. 0 migrations exist. Migrations will live in `server/src/main/resources/db/migration`.
- **Configuration:** `application.yaml` has no datasource. Only Testcontainers runs provide one.
- **Timezone:** TBD — to be decided in an ADR.

## 10. Navigation
TBD after docs architecture approval. Drafts go to `docs/_drafts/`.
- **Global rules:** `~/.claude/CLAUDE.md`

---
*Maintainer notes: v0, pending the docs architecture (v1 adds navigation, context loading and output paths). The project-local `.claude/` directory is git-ignored and backed up nowhere: losing this machine loses its agents, skills and settings.*
