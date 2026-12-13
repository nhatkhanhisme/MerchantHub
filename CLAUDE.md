# MerchantHub — Claude Code Master Context

Status: Approved · Version: v1 · Updated: 2026-12-13

Global rules (change-size limits, commits, verification, secret hygiene) live in `~/.claude/CLAUDE.md`. Document rules live in `docs/README.md`. This file adds agent behaviour for this project only.

## 1. Platform & Mission
- **Domain:** Multi-tenant B2B SaaS for SME retailers: catalog/inventory, orders, chat, AI-assisted marketing.
- **Nature:** University portfolio project that simulates an enterprise SaaS. **Not production-ready.**
- **Scope:** Backend and frontend. Only the backend skeleton exists. The frontend has not started.
- **Tech Stack (verified in the repo):**
    - **Backend:** Java 21, Spring Boot 4.0.7, Maven, single module in `server/`, base package `com.merchanthub.server`.
    - **Starters:** Web MVC, Data JPA, Flyway, Security, Validation, Actuator; springdoc-openapi 3.0.2; Lombok.
    - **Database:** PostgreSQL (see §9).
    - **Frontend:** not started. Stack and repo layout are decided by ADRs.
- **Goal:** Owned by `docs/01-product/PRD.md`. Do not infer product goals from this file.
- **Current phase:** Foundation and pre-implementation planning. No feature code and no application code.

## 2. Ownership Matrix (Zero-Overlap Rules)
Solo project. Khanh owns every zone and is the only approver.

| Zone | Primary Owner | Mandatory Workflow |
|------|---------------|-------------------|
| `server/**` | Khanh | `./mvnw test` passes (Docker running) before any commit that touches it. |
| `server/src/main/resources/db/migration` | Khanh | Flyway migrations only. Destructive SQL needs Khanh's approval. |
| `docs/**`, `CLAUDE.md` | Khanh | Rules in `docs/README.md`. |
| Frontend | Khanh | Not started. Location set by ADR. |
| `.claude/` | Khanh | Git-ignored and personal. Nothing committed may depend on it. |

## 3. The "Harness" — Execution Hard-Limits
- **Global limits:** Change size, file size, commit and verification rules come from `~/.claude/CLAUDE.md`. They are not restated here.
- **Branches:** Work on a topic branch created from `develop`. Never commit to `develop` or `main` directly. Never push unless Khanh asks.
- **Plan first:** No application code without an Approved plan. Route every change by type: `docs/README.md` §8.
- **Gates:** Document gates and who approves them: `docs/README.md` §2 and §8. An agent never moves its own work past Draft or In Review.
- **External actions:** Creating, editing or closing GitHub issues, pushing and opening pull requests need Khanh's approval first.
- **Scope control:** One concern per commit. Out-of-scope findings go to a question list or a proposed GitHub issue, never into the diff.
- **Unverifiable work:** Say what could not be verified, why, and what remains uncertain.

## 4. Local Build, Test & Run
No deployment target exists yet. Run every command from `server/`.
- **Build:** `./mvnw package` (runs the tests, so Docker is required).
- **Test:** `./mvnw test`. Docker must be running: `ServerApplicationTests` starts PostgreSQL through Testcontainers.
- **Single test:** `./mvnw test -Dtest=Class#method`
- **Local run:** `./mvnw spring-boot:test-run` starts the app through `TestServerApplication` with a Testcontainers PostgreSQL.
- Use `spring-boot:test-run`, not `spring-boot:run` — no datasource is configured.
- **Never** disable database auto-configuration to make tests pass.

## 5. Data & Machine Learning Discipline
Not applicable until the PRD and ADRs exist.

## 6. Environment & Security Hygiene
- **Secrets and `.env`:** Global rules apply. pre-tool-guard blocks staging `.env` files.
- **Human-in-the-loop boundaries:** Khanh reviews before any change to authentication, authorization, tenant isolation, password or token handling, destructive migrations, or payments/money (when introduced).
- **Tenant isolation:** Never weaken it. The mechanism is set by an ADR.
- **Hooks:** Never set `disableAllHooks` in project settings. It would turn off the global pre-tool-guard.

## 7. Subagent Orchestration & Workflow
Harness = Superpowers skills + built-in /code-review only. No custom agents or skills. MCP tools (Context7, Firecrawl, GitHub) are allowed for lookup and external actions.

Use these harness tools. Do not invent a parallel process. Document states per stage: `docs/README.md` §8.

| Stage | Tool |
|-------|------|
| Discovery | `brainstorming`; Context7 for library docs (never trust memory for Spring Boot 4); Firecrawl for research; GitNexus once code exists |
| Spec review | 1. brainstorming builder check: feasibility, completeness. 2. `requesting-code-review` on the committed Draft, with a docs checklist: missing requirements, wrong assumptions, edge cases, inconsistencies with `docs/README.md`, ID/section/gate correctness; then Khanh |
| Planning | `writing-plans` |
| Plan review | `requesting-code-review` on the committed plan and its ADRs, then Khanh |
| Implementation | `test-driven-development`; `subagent-driven-development` or `executing-plans`; `using-git-worktrees` |
| Verification | `verification-before-completion`, plus the AC check in `docs/README.md` §7 |
| Code review | Built-in `/code-review`; handle findings with `receiving-code-review` |
| Docs sync, handoff | Rules in §8 |
| Finish | `finishing-a-development-branch` |

- **Output paths:** these override the Superpowers defaults. Never write to `docs/superpowers/`.
    - brainstorming → `docs/02-requirements/features/<AREA>-<name>.md`. Register the AREA code first.
    - writing-plans → `docs/05-planning/plans/<PLAN-ID>-<name>.md`. Take the PLAN-ID from `docs/05-planning/README.md` first.
- **Spec vs plan:** The spec's normative content is FR, BR, UC and AC. Technical ideas from brainstorming go in the spec's final "Notes for planning (non-normative)" section; writing-plans moves them into the plan's "Technical approach (draft)" section and deletes the spec section.
- **Reviews:** Every spec and plan is reviewed before Khanh sees it for approval. Handle every review's findings with `receiving-code-review`: verify each, push back when wrong. Record findings and their resolution in the document's Review section, labelled by reviewer.
- **ADRs:** When a plan makes an architecture decision, write `docs/03-architecture/decisions/ADR-nnnn-<title>.md` with `Status: Proposed`. List it in the plan so Khanh accepts it explicitly.
- **Code review:** Check that the built-in `/code-review` is available before invoking it. If it is not, say so. Never skip review silently.
- **`/retro`:** Do not run it. Ignore the Stop hook's `/retro` suggestion until the skill is fixed in sample-agents.
- **Backlog:** GitHub Issues and Projects in `nhatkhanhisme/MerchantHub`, through the GitHub MCP. One issue per plan; tasks are plan checkboxes; one PR per task, referencing the plan's issue.

## 8. Memory, Continuity & Documentation Rules
- **Document rules:** `docs/README.md` (statuses, gates, labels, ownership, naming, IDs, traceability). Read it before any docs work.
- **Context loading:** Always read this file, `docs/07-progress/status.md` and the latest handoff it links. Then, by task type:
    - feature work: the feature spec, the architecture docs and ADRs it links, the plan
    - bug fix: the feature spec and its tests
    - docs work: `docs/README.md`
- **Conflicts:** Approved beats Draft. A superseding ADR wins. Any other conflict: stop and ask.
- **Missing requirements:** Stop, add the item to the spec's "Open questions", and ask. Never fill a gap with a guess.
- **Docs sync:** Before claiming a task done, list the docs the change affects (use the update triggers in `docs/README.md` §5). Update them or state why none are affected, and update `status.md`.
- **Handoff:** At the end of a session with unfinished work, write `docs/07-progress/handoffs/YYYY-MM-DD-<topic>.md` from the template and link it from `status.md`.
- **Language:** All docs, filenames and directory names are in English.
- **Memory:** Claude's persistent memory holds working-style preferences only. Project facts belong in `docs/`.

## 9. Database & Timezone Rules
- **Database (verified):** PostgreSQL. Tests use a Testcontainers `postgres:18` container, the newest major Flyway has verified. Revisit when the hosting ADR exists.
- **Schema:** Changes go through Flyway only. 0 migrations exist. Migrations will live in `server/src/main/resources/db/migration`.
- **Configuration:** `application.yaml` has no datasource. Only Testcontainers runs provide one.
- **Timezone:** TBD — to be decided in an ADR.

## 10. Navigation
- **Document rules and full tree:** `docs/README.md`
- **Where work stands:** `docs/07-progress/status.md`, then the latest `docs/07-progress/handoffs/` note
- **Product:** `docs/01-product/PRD.md` · **Requirements:** `docs/02-requirements/` (`SRS.md`, `features/`)
- **Architecture and decisions:** `docs/03-architecture/` (`decisions/` for ADRs)
- **Plans:** `docs/05-planning/plans/` · **Engineering conventions:** `docs/06-engineering/`
- **Templates:** `docs/_templates/` · **Unplaced proposals:** `docs/_drafts/`
- **Global rules:** `~/.claude/CLAUDE.md`

Most of these files are created on demand: `docs/README.md` §4 lists each trigger. A missing file means its trigger has not occurred; never create an empty placeholder.

---
*Maintainer notes: v1. The project-local `.claude/` directory is git-ignored and backed up nowhere: losing this machine loses its agents, skills and settings.*
