# Documentation Architecture (Proposal)

| Field | Value |
|---|---|
| Status | Draft |
| Owner | Khanh (sole approver) |
| Author | Claude |
| Created | 2026-12-13 |
| Updated | 2026-12-13 |
| Becomes | `docs/README.md` (rules only) + CLAUDE.md v1 after approval (Stop 3) |

**Fact markers:** `[Fact]` verified in the repo or harness · `[Decided]` stated by Khanh · `[Proposal]` Claude's suggestion, not approved · `[Assumption]` unverified premise. Untagged text is part of the proposal.

---

## 1. Changes to the starting tree

| # | Change | Reason |
|---|---|---|
| C1 | Drop `00-foundation/overview.md` | Owned by the PRD and summarized in CLAUDE.md §1. A third copy drifts. |
| C2 | Fold `00-foundation/scope.md` into the PRD ("Scope & non-goals") | Scope is a product decision tied to priorities, which the PRD owns. |
| C3 | Drop `03-architecture/c4/`; C4 Level 1–2 diagrams live in `03-architecture/overview.md` | Level 1–2 diagrams are the overview. Add the folder when Level 3 diagrams exist. |
| C4 | `database/` holds conventions and an ERD, never table definitions | `[Fact]` Flyway is the only schema path; migrations own the schema. |
| C5 | `api/` holds conventions, never an endpoint list | `[Fact]` springdoc-openapi is a dependency; the generated OpenAPI document owns endpoints. |
| C6 | No ADR index; next ADR number = highest existing + 1 | An index would be a second owner of ADR titles and statuses. |
| C7 | `00-foundation/` keeps `constraints.md` and `glossary.md` only | Every other document needs them; nothing else owns them. |
| C8 | Lighter "Now" set (§2) and three gate classes (§5) | Keeps the bootstrap proportionate for a solo developer. |

---

## 2. Final tree

**Now** = before the first feature code. **On demand** = created when its named trigger occurs. **Conditional** = only if its trigger ever occurs.

```
CLAUDE.md                                   Now          entry point (exists, v0)
docs/
  README.md                                 Now          rules of this documentation system + ownership matrix
  00-foundation/
    constraints.md                          Now          limits Khanh imposes (not NFRs, not the stack)
    glossary.md                             Now          the only owner of terms
  01-product/
    PRD.md                                  Now          vision, goals, personas, journeys, scope, priorities, metrics
  02-requirements/
    SRS.md                                  Now          actors, NFRs, external interfaces, cross-cutting rules, ID registry
    features/<AREA>-<name>.md               On demand    trigger: a feature is brainstormed
  03-architecture/
    overview.md                             On demand    trigger: before the first plan
    domain-model.md                         On demand    trigger: first spec that introduces a persistent entity
    security-model.md                       On demand    trigger: first spec touching users, roles or tenant-owned data
    database/conventions.md                 On demand    trigger: before the first migration
    database/erd.md                         On demand    trigger: before the first migration
    api/conventions.md                      On demand    trigger: before the first endpoint
    decisions/ADR-nnnn-<title>.md           On demand    trigger: a decision is needed (foundation ADRs: §6)
  04-design/
    ux-guidelines.md                        On demand    trigger: first UI feature spec
    design-system.md                        On demand    trigger: first UI feature spec
    user-flows/<AREA>-<flow>.md             Conditional  trigger: a UI feature has a multi-screen flow
    wireframes/<AREA>-<screen>.<ext>        Conditional  trigger: a screen is being designed
  05-planning/
    README.md                               On demand    trigger: before the first plan (PLAN-ID registry)
    roadmap.md                              On demand    trigger: PRD approved with more than one milestone
    plans/<PLAN-ID>-<name>.md               On demand    trigger: a spec is Approved
  06-engineering/
    testing-strategy.md                     On demand    trigger: before the first plan
    coding-standards.md                     On demand    trigger: first repeated review finding, or first plan needing a convention no ADR covers
    error-handling.md                       On demand    trigger: before the first endpoint
    security-guidelines.md                  On demand    trigger: before the first endpoint or credential/token handling
    logging-monitoring.md                   On demand    trigger: first plan adding logs/metrics beyond framework defaults
    deployment.md                           Conditional  trigger: hosting ADR accepted
  07-progress/
    status.md                               Now          current snapshot (bootstrap progress first)
    handoffs/YYYY-MM-DD-<topic>.md          On demand    trigger: a session ends with unfinished work
  08-research/
    evaluations/<topic>.md                  On demand    trigger: a non-trivial comparison feeds an ADR
    spikes/<topic>.md                       On demand    trigger: a time-boxed experiment runs
  _templates/                               Now          templates (Stop 4)
  _drafts/                                  Now          proposals with no final home yet
```

**Naming** `[Decided]`: ID-based, no dates. Exceptions: handoffs are dated `[Decided]` (time-ordered, no ID); research notes use a topic slug (no ID). Superpowers output paths are overridden by CLAUDE.md v1 `[Decided]`; `[Fact]` Superpowers' own defaults are dated files under `docs/superpowers/`, and CLAUDE.md instructions take precedence over skills.

**File size:** a document nearing 500 lines is split by AREA into a folder; one index file in that folder keeps ownership.

---

## 3. Groups

### 3.1 `docs/README.md`
- **Purpose / question:** rules of this system. "How do I write, name, label, review and move a document?"
- **Content:** statuses and gate classes, fact markers, ID rules and registry locations, naming, labels, change-type routing (§5.3), the ownership matrix (§4, the only copy), `_drafts/` rules, docs-sync rule, split rule.
- **Relationships:** CLAUDE.md links to it and does not restate it.
- **Triggers:** a rule changes (full gate).
- **Agent use:** read before any docs work.

### 3.2 `00-foundation/`
- **Purpose / question:** fixed inputs. "What limits are imposed, and what do our words mean?"
- **`constraints.md`:** only limits Khanh imposes: solo developer, portfolio purpose, not production-ready, budget, deadline. Not the stack (ADRs own it), not NFRs (SRS owns them).
- **`glossary.md`:** term, definition, words to avoid. Co-drafted with the PRD; a term enters when a document first uses it.
- **Relationships:** every document links terms here instead of defining them. Glossary depends on nothing.
- **Agent use:** read the glossary before writing a spec; an undefined term is an open question.

### 3.3 `01-product/PRD.md`
- **Purpose / question:** "What problem, for whom, in what order, and how do we know it worked?"
- **Content:** vision, goals, personas (with IDs), journeys, scope & non-goals, prioritized capabilities, success metrics, open questions.
- **Relationships:** specs trace to a PRD capability; SRS actors reference persona IDs; roadmap orders PRD priorities without restating them.
- **Triggers:** brainstorming with Khanh; his earlier product decisions are input only there.
- **Agent use:** never extend from inference. A capability not in the PRD is out of scope.

### 3.4 `02-requirements/`
- **Purpose / question:** "What must the system do, and how is it verified?"
- **`SRS.md`:** actors (each references a persona ID), NFRs with measurable targets and IDs (`NFR-<AREA>-<nn>`, `SYS` for system-wide), external interfaces, cross-cutting rules stated as rules (e.g. "tenant data is isolated"), never mechanisms. Values that depend on an undecided ADR are written `TBD (ADR-nnnn)`. **ID registry:** AREA codes and next free number per ID type and area.
- **`features/<AREA>-<name>.md`:** PRD link, FR, BR, UC, AC (Given/When/Then), out of scope, open questions, linked GitHub issues `[Decided]`, Review section. The AREA code is registered before the file is created.
- **Coverage rule:** every FR, BR and UC maps to at least one AC; the spec reviewer checks this.
- **Agent use:** the spec is the only source of feature behaviour. A gap goes to "Open questions", then stop.

### 3.5 `03-architecture/`
- **Purpose / question:** "Where does code go, what may it talk to, and why?"
- **`overview.md`:** C4 Level 1–2 diagrams and the module structure, as decided by ADRs.
- **`domain-model.md`:** aggregates, entities, relationships. Invariants link BR IDs in specs; they are not restated.
- **`security-model.md`:** roles (each references an SRS actor ID), permission matrix, tenant boundaries as permissions.
- **`database/`:** conventions and ERD; tenancy and audit details link their ADRs.
- **`api/conventions.md`:** owns the error response format; pagination, authentication and versioning per their ADRs.
- **`decisions/ADR-nnnn-<title>.md`:** context, options, decision, consequences. Owns the rationale and the chosen mechanism (e.g. how tenant isolation is enforced).
- **Agent use:** read linked docs before planning. A decision lives only in an ADR. Library facts come from Context7.

### 3.6 `04-design/` (frontend in scope `[Decided]`, stack undecided)
- **Purpose / question:** "What does the user see and how do they move through it?"
- **Content:** UX principles and the design system once the frontend stack ADR exists; flows reference UC IDs and never restate steps; journeys stay in the PRD.
- **Agent use:** browser tests use Playwright `[Decided]` once a frontend exists and cite AC IDs like backend tests.

### 3.7 `05-planning/`
- **Purpose / question:** "What is next, and what are the exact steps?"
- **`README.md`:** PLAN-ID registry (next free number per area), the TASK ID form `TASK-<AREA>-<plan nn>-<nn>` `[Decided]`.
- **`roadmap.md`:** milestones (goal, included PRD capabilities by reference, exit criteria). Owner of milestones (Q3).
- **`plans/<PLAN-ID>-<name>.md`:** spec link, issue links, AC IDs covered, technical approach, ADRs referenced (each listed for explicit acceptance), tasks with checkboxes, Review section, verification evidence.
- **Agent use:** implement only tasks of an Approved plan; record deviations in the plan before acting.

### 3.8 `06-engineering/`
- **Purpose / question:** "What conventions must every change follow?"
- **`testing-strategy.md`:** test levels, when Testcontainers is used, naming, the `@DisplayName("AC-<AREA>-<nn>: …")` rule, how NFR IDs are verified.
- **`coding-standards.md`:** judgement-call rules only; anything mechanical becomes a check.
- **Others:** `error-handling.md` references `api/conventions.md`; `security-guidelines.md` references `security-model.md`; `deployment.md` follows the hosting ADR.
- **Agent use:** read before implementing; reviewers cite rules by section.

### 3.9 `07-progress/`
- **`status.md`:** the resume point: phase, bootstrap step or active plan, branch, blockers, next action, link to the latest handoff. Never copies the GitHub board.
- **`handoffs/`:** the session narrative status.md cannot hold: what was tried, why the session stopped, uncommitted state, decisions pending. Superseded by the next handoff; history stays in git.
- **Agent use:** read status.md, then the handoff it links, at session start.

### 3.10 `08-research/`
- **Content:** evaluations (options, criteria, sources with URL and date, recommendation) and spikes (goal, time box, result).
- **Relationships:** evidence for ADRs and specs; never authoritative on its own.

### 3.11 `_templates/` and `_drafts/`
- **`_templates/`:** templates for Now docs plus feature spec, plan, ADR and handoff (Stop 4).
- **`_drafts/`:** proposals with no final home, and Superpowers output plus handoffs until CLAUDE.md v1 `[Decided]`. After v1, specs and plans are created at their final path with `Status: Draft`, and drafted handoffs move to `07-progress/handoffs/`. A file leaves `_drafts/` when approved or rejected.

---

## 4. Responsibility matrix (moves to `docs/README.md`; the only copy)

| Document | Owns | Depends on | Consumers | Update trigger | Gate | Label |
|---|---|---|---|---|---|---|
| CLAUDE.md | Agent behaviour, gates, navigation, repo facts | README | Every session | Workflow change | Full | Now |
| README.md | Docs rules, ownership matrix | — | All authors | Rule change | Full | Now |
| constraints.md | Imposed limits | — | PRD, ADRs | Limit change | Light | Now |
| glossary.md | Terms | — | All docs | New/changed term | Light | Now |
| PRD.md | Vision, personas, journeys, scope, priorities, metrics | constraints, glossary | SRS, specs, roadmap | Scope/priority change | Full | Now |
| SRS.md | Actors, NFRs, interfaces, cross-cutting rules | PRD, ADRs | Specs, architecture | New actor/NFR/rule | Full | Now |
| SRS ID registry | Next free IDs, AREA codes | — | Spec authors | New ID (same commit) | Living; new AREA: Light | Now |
| features/*.md | FR, BR, UC, AC of one feature | PRD, SRS, glossary | Plans, tests, design | Behaviour change | Full | On demand |
| ADR-nnnn | Rationale and mechanism of one decision | research | Everyone | New decision | Full | On demand |
| overview.md | Containers, module structure | ADRs | Plans | Structure change | Light | On demand |
| domain-model.md | Aggregates, relationships | glossary, specs | Plans, database | Entity change | Light | On demand |
| security-model.md | Roles, permissions, tenant boundaries | SRS, specs, ADRs | Plans, guidelines | Role/permission change | Full | On demand |
| database/*.md | Data conventions, ERD | domain-model, ADRs | Plans, migrations | Convention/entity change | Light | On demand |
| api/conventions.md | Error format, API conventions | ADRs | error-handling, frontend | Convention change | Light | On demand |
| 04-design/* | UI rules, flows, wireframes | frontend ADR, specs | Frontend work | Design change | Light | On demand / Conditional |
| 05-planning/README.md | PLAN-ID registry | — | writing-plans | New plan (same commit) | Living | On demand |
| roadmap.md | Milestones | PRD | status, plans | Milestone change | Light | On demand |
| plans/*.md | Approach, tasks, review, evidence | spec, ADRs, architecture | Implementation | Plan change | Full; checkboxes/evidence: Living | On demand |
| 06-engineering/* | Engineering conventions | ADRs, security-model | Implementation, review | Convention change | Light | On demand / Conditional |
| status.md | Current snapshot | plans, roadmap | Every session | End of every task | Living | Now |
| handoffs/*.md | Session narrative | status | Next session | Session ends unfinished | Living | On demand |
| 08-research/* | Evidence with sources | — | ADRs, specs | Research done | Living | On demand |

**Outside `docs/`:** change history (git), issue and board state (GitHub Issues/Projects `[Decided]`), endpoints (generated OpenAPI), schema (Flyway migrations).

**Ownership chains:** persona (PRD) → actor (SRS, cites persona) → role (security-model, cites actor). Rule (SRS) → mechanism (ADR) → conventions (database/api docs, cite ADR). BR (spec) → invariant (domain-model, cites BR).

---

## 5. Lifecycle, gates and routing

### 5.1 Statuses and gate classes
```
Draft ──review──▶ In Review ──Khanh──▶ Approved ──merged──▶ Implemented ──▶ Deprecated / Superseded
ADR:  Proposed (≈ In Review) ──Khanh──▶ Accepted (≈ Approved) ──▶ Superseded by ADR-nnnn
```
- **Full gate:** Draft → `sonnet-reviewer` (specs also get the brainstorming builder check first) → In Review → Khanh → Approved.
- **Light gate:** Draft → Khanh → Approved. No mandatory agent review.
- **Living:** updated by agents as work happens; reviewed in the diff; no status change. Applies to status.md, handoffs, registry counters, plan checkboxes and evidence, Review sections, research notes.
- Changing a Full or Light document after approval returns it to In Review (or Draft for Light) with the same gate.
- **IDs are never reused.** A removed requirement keeps its ID with status `Retired`. A changed AC gets a new ID; the old one is retired. A new ID and its counter bump go in the same commit; only one branch at a time edits a registry.

### 5.2 Feature workflow mapped to the harness

| Stage | Tool | State change | Gate |
|---|---|---|---|
| Discovery | brainstorming (+ Context7, Firecrawl) | AREA registered; spec created at final path: Draft | — |
| Spec review | builder check, then `sonnet-reviewer` (incl. coverage rule) | Draft → In Review; findings in Review section | All findings resolved or answered |
| Spec approval | Khanh | → Approved | **Gate 1** |
| Planning | writing-plans | Plan: Draft; ADRs: Proposed | Spec Approved |
| Plan review | `sonnet-reviewer` (plan and its ADRs) | Draft → In Review | Findings resolved |
| Plan approval | Khanh, accepting each listed ADR explicitly | Plan → Approved; each ADR → Accepted | **Gate 2** |
| Implementation | TDD; subagent-driven-development or executing-plans; worktrees | Checkboxes (Living) | Plan Approved |
| Verification | verification-before-completion; grep each AC ID of the plan in `server/src/test` | Evidence in plan | Every listed AC has a passing test |
| Code review | built-in `/code-review`; requesting/receiving-code-review | Fixes | No open important findings |
| Docs sync | rule | Affected docs updated or "none" stated; status.md updated | Done before Finish |
| Finish | finishing-a-development-branch | Plan → Implemented; spec → Implemented when all its ACs are covered by merged plans | **Gate 3**: Khanh merges |
| Handoff | rule | Handoff written; status.md links it | Session ends unfinished |

The Implemented status is committed on the branch, so it reaches `develop` only through Khanh's merge. A rejected merge reverts it.

### 5.3 Change-type routing

| Change type | Documents | Gates |
|---|---|---|
| New feature or behaviour change | spec (new or revised) → plan | 1, 2, 3 |
| Bug: code contradicts an existing AC | issue; regression test citing the AC; no spec change | code review, 3 |
| Bug: the AC itself is wrong or missing | spec revision first, then as above | 1, then as above |
| Refactor, no behaviour change | issue; plan only if it exceeds the global change-size limit | code review, 3 |
| Dependency, build or config change | issue; ADR if it changes an architecture decision | ADR gate if any; code review, 3 |
| Architecture decision outside a plan | ADR | Full |
| Docs-only change | per the document's gate class | per class |

---

## 6. Bootstrap order (before the first feature)

1. `docs/README.md`, CLAUDE.md v1 (Stop 3), and `07-progress/status.md` tracking these steps.
2. `_templates/` (Stop 4).
3. `constraints.md` (Light).
4. `PRD.md` (Full), with `glossary.md` co-drafted (Light).
5. Foundation ADRs, each Proposed until Khanh accepts. Candidates only, none chosen here: backend architecture style, frontend stack, frontend repo layout, multi-tenancy mechanism, authentication approach, hosting, timezone handling.
6. `SRS.md` (Full): actors, NFRs, cross-cutting rules, ID registry with AREA codes. `TBD (ADR-nnnn)` allowed for still-open ADRs.
7. Then on demand: `roadmap.md` if more than one milestone; `overview.md`, `testing-strategy.md` and `05-planning/README.md` before the first plan.
8. First feature: brainstorming → spec → … (§5.2).

---

## 7. CLAUDE.md v1 delta (for Stop 3)

- §8 documentation rules → one link to `docs/README.md`.
- §10 navigation → paths from §2; context loading by task type `[Decided]`.
- §7 output paths → final paths `[Decided]`; handoffs → `07-progress/handoffs/` `[Decided]`; change-type routing → link to README.
- §1/§9 keep verified repo facts only; decisions link their ADRs once they exist.

---

## 8. Self-check

| # | Question | Answer |
|---|---|---|
| 1 | Does a new session know what it may implement? | Yes: Approved plan tasks only (§5.2); status.md names the plan; §5.3 routes non-feature changes. |
| 2 | Can it plan without inventing rules? | Yes: specs own behaviour; gaps go to Open questions; `TBD (ADR-nnnn)` instead of guesses. |
| 3 | Can it trace requirement → plan → test? | Yes: coverage rule, AC list in plan, `@DisplayName`, grep at verification, IDs never reused. |
| 4 | Can it continue another session? | Yes: status.md from bootstrap step 1, linking the latest handoff. |
| 5 | Any information with two owners? | Resolved per §4 chains. Open: milestones (Q3), task state (Q6). |
| 6 | Does every stage map to a tool or rule? | Yes (§5.2, §5.3). |
| 7 | Too heavy for a solo developer? | 6 Now docs; three gate classes; full review only for PRD, SRS, specs, plans, ADRs, security model, README. |

---

## 9. Questions for Khanh

1. **Tree changes C1–C8:** accept, or keep any dropped file?
2. **Brainstorming output split:** requirements (FR/BR/UC/AC) go in the feature spec; the technical approach goes into the plan via writing-plans. Accept?
3. **Milestones:** `[Proposal]` `roadmap.md` owns milestones and GitHub milestones are not used. Or GitHub milestones own them and `roadmap.md` is dropped?
4. **AREA codes:** assigned in the SRS registry once the PRD exists. Agree?
5. **Gate classes:** accept Full / Light / Living as assigned in §4?
6. **Issue granularity:** `[Proposal]` one GitHub issue per plan; task state lives in the plan's checkboxes; the board tracks issues. Or one issue per task (then the board owns task state and plans drop checkboxes)?
7. **Backlog repo:** which GitHub repository holds the MerchantHub issues and Projects board?
8. **NFR IDs:** `NFR-<AREA>-<nn>`, with `SYS` for system-wide NFRs. Accept?
9. **Foundation ADR candidates (§6 step 5):** is the list complete?

---

## Review

### sonnet-reviewer, round 1 (2026-12-13)

| # | Severity | Finding (short) | Resolution |
|---|---|---|---|
| 1 | critical | CLAUDE.md v0 unreconciled: `00-overview`, `09-decisions/`, ADR 003/004, Redis, RabbitMQ, tenancy strategy | **Rejected.** `[Fact]` committed CLAUDE.md v0 (58b2c33, 80305fe) contains none of these; `grep` finds no match. The reviewer saw the pre-reset CLAUDE.md, deleted before v0. A v1 delta list was still added (§7). |
| 2 | high | "Changed Approved doc → In Review" breaks living docs | Accepted: Living class (§5.1). |
| 3 | high | SRS before ADRs; PRD ↔ glossary cycle | Accepted: ADRs before SRS, `TBD (ADR-nnnn)` allowed; glossary depends on nothing, co-drafted with PRD (§6). |
| 4 | high | status.md created last | Accepted: bootstrap step 1 (§6). |
| 5 | high | Multiple owners (tenancy, invariants, actors/roles, stack, matrix, docs-sync, task state, issue links) | Accepted except issue links: specs and plans both link issues `[Decided]` by Khanh. Ownership chains added (§4); task state is Q6. |
| 6 | high | No route for bugs, refactors, deps, docs-only | Accepted: change-type routing (§5.3). |
| 7 | high | ID reuse, FR→AC coverage, NFR IDs, TASK IDs, spec IDs | Accepted: never reuse, coverage rule, NFR IDs (Q8), TASK form registered. Spec IDs rejected: `<AREA>-<name>.md` is `[Decided]`. |
| 8 | high | "On demand" has no concrete triggers | Accepted: trigger per document (§2). |
| 9 | medium | Superpowers output paths assumed | Partly: paths are `[Decided]` by Khanh and verified in Stop 0 (`[Fact]` defaults are dated `docs/superpowers/` files; CLAUDE.md overrides skills). Marked in §2; AREA registered before file creation. |
| 10 | medium | Implemented before merge; multi-plan specs | Partly: Implemented reaches `develop` only through the merge (§5.2 note). Multi-plan rule added. |
| 11 | medium | ADRs accepted implicitly at Gate 2 | Accepted: explicit acceptance, status mapping, reviewer named. |
| 12 | medium | Registry counters drift across worktrees | Accepted: same-commit bump, one branch at a time. |
| 13 | medium | Handoff overlaps status.md | Partly: handoffs `[Decided]`; scopes separated (§3.9). |
| 14 | medium | Pre-decided content (Mermaid, tenant columns, module map, AREA codes) | Accepted: phrased "per ADR"; AREA suggestions removed. Playwright kept: `[Decided]`. |
| 15 | medium | Too heavy | Accepted: 6 Now docs, gate classes (C8). |
| 16 | medium | Roadmap vs GitHub milestones | Kept as Q3 with a recommendation. |
| 17 | low | Retro mentions; "v0 §8 retrospectives" | Partly: retro mentions removed. The v0 claim is false (see #1). |
| 18 | low | No split rule; docs-sync vs one-concern commits | Accepted: split rule (§2). Docs sync may be its own commit on the same branch. |
