# MerchantHub Documentation System

| Field | Value |
|---|---|
| Status | Approved (v7) |
| Owner | Project Owner |
| Approved | 2026-12-22 (v7), 2026-12-20 (v6), 2026-12-18 (v5), 2026-12-18 (v4), 2026-12-17 (v3), 2026-12-17 (v2), 2026-12-13 (v1) |
| Updated | 2026-12-20 |
| Source | Proposal `docs/_drafts/docs-architecture.md` (commit 54846ea), with the Project Owner's answers |

This file owns the rules for documents: statuses, gates, labels, the tree, ownership, naming, IDs and traceability. Agent behaviour (context loading, reviews, docs sync, handoffs) lives in `/AGENTS.md`, shared by every agent; Claude Code-only additions live in `/CLAUDE.md`.

Apply the communication and privacy rules in [AGENTS.md §10](../AGENTS.md#communication-and-privacy) to all new content, including template examples.

## 1. Fact markers
Inside any document, mark content that is not plain approved text:
- `[Fact]`: verified in the repo, harness or a cited source.
- `[Decided]`: stated by the Project Owner.
- `[Proposal]`: suggested, not approved.
- `[Assumption]`: unverified premise.

Untagged text carries the document's status.

## 2. Statuses and gate classes
```
Draft ──review──▶ In Review ──Project Owner──▶ Approved ──merged──▶ Implemented ──▶ Deprecated / Superseded
ADR:  Proposed (= Draft) ──commit──▶ agent review ──findings resolved──▶ Project Owner ──▶ Accepted ──▶ Superseded by ADR-nnnn
                                                                        └──▶ Rejected
```
- **Full gate:** Draft → agent review → In Review → Project Owner → Approved. Feature specs get the brainstorming builder check, then the agent review. Everything else in this class gets the agent review. An agent that did not write the document reviews using `requesting-code-review` or `cross-review` when available, otherwise manually (`docs/06-engineering/agent-collaboration.md`). The Draft is committed first (for an ADR, the Draft is its Proposed state); the review runs on that commit range with a docs checklist (missing requirements, wrong assumptions, edge cases, inconsistencies with this file, ID/section/gate correctness).
- **Light gate:** Draft → Project Owner → Approved. No mandatory agent review.
- **Living:** updated as work happens, reviewed in the diff, no status change.
- Only the Project Owner moves a document to Approved, Accepted, Rejected, Deprecated or Superseded.
- Changing an Approved document sends it back through its gate. Full: the revision returns to Draft, is committed, gets the agent review, then moves to In Review. Light: back to Draft.
- **ADR path:** a new ADR is created `Proposed`, which is its Draft state: Proposed does not mean reviewed. Commit it, run the agent review on that commit, and record findings and resolutions in the ADR's own Review section. Only then does the Project Owner accept or reject it.
- An Accepted ADR is never edited to change its decision. A new ADR with `Supersedes` replaces it, and the Project Owner marks the old one `Superseded by ADR-nnnn`.
- **Rule documents** (this file, `AGENTS.md`, `CLAUDE.md`, `agent-collaboration.md`, `agent-orchestration.md`) have no Review section. Exception, at the Project Owner's request: they are reviewed in chat. The Full-gate order still applies to those that have a Full gate: the Draft is committed, the review runs on that committed range, and only then does the Project Owner approve. While the review runs, `status.md` records the review base and Owner. In order: the writer records the findings and resolutions, labelled by reviewer, in one review record per unit (`docs/07-progress/handoffs/`), appended each round and linked from `status.md`; that evidence is committed before the Project Owner is asked to approve; the Project Owner decides; the record is closed in the commit that records the decision. The approval commit may cite the record; its message is not the only record, because commit bodies are lost on a squash merge.
- Editorial fixes (typos, formatting, broken links; no change in meaning) to an Approved document, including an Accepted ADR, need no new approval. Use a separate commit prefixed `docs(editorial):` and mention it in the session report.
- A plan becomes Implemented when its last task is merged. A spec becomes Implemented when every one of its ACs is covered by merged plans. The status change is committed on the branch, so it reaches `develop` only through the Project Owner's merge.

## 3. Labels
- **Now:** exists before the first feature code.
- **On demand:** created when its trigger in §4 occurs, not before.
- **Conditional:** created only if its trigger ever occurs.

Never create an empty placeholder document.

## 4. Tree
```
AGENTS.md                                   Now          shared agent entry point (Codex reads it; Claude Code imports it)
CLAUDE.md                                   Now          Claude Code additions; imports AGENTS.md
docs/
  README.md                                 Now          this file
  00-foundation/
    constraints.md                          Now          limits the Project Owner imposes (not NFRs, not the stack)
    glossary.md                             Now          the only owner of terms
  01-product/
    PRD.md                                  Now          vision, goals, personas, journeys, scope & non-goals, priorities, metrics
  02-requirements/
    SRS.md                                  Now          actors, NFRs, external interfaces, cross-cutting rules, ID registry
    features/<AREA>-<name>.md               On demand    trigger: a feature is brainstormed
  03-architecture/
    overview.md                             On demand    trigger: before the first plan. Mermaid C4 Context and Container diagrams
    domain-model.md                         On demand    trigger: first spec introducing a persistent entity
    security-model.md                       On demand    trigger: first spec touching users, roles or tenant-owned data
    database/conventions.md                 On demand    trigger: before the first migration
    database/erd.md                         On demand    trigger: before the first migration
    api/conventions.md                      On demand    trigger: before the first endpoint
    decisions/ADR-nnnn-<title>.md           On demand    trigger: a decision is needed (§9)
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
    agent-collaboration.md                  Now          roles, ownership, handoff and review between agents (complete Direct Mode)
    agent-orchestration.md                  Now          Orchestrated Mode: activation, authority, contracts, recovery
    testing-strategy.md                     On demand    trigger: before the first plan
    coding-standards.md                     On demand    trigger: first repeated review finding, or first plan needing a convention no ADR covers
    error-handling.md                       On demand    trigger: before the first endpoint
    security-guidelines.md                  On demand    trigger: before the first endpoint or credential/token handling
    logging-monitoring.md                   On demand    trigger: first plan adding logs/metrics beyond framework defaults
    deployment.md                           Conditional  trigger: hosting ADR accepted
  07-progress/
    status.md                               Now          current snapshot and resume point
    handoffs/YYYY-MM-DD-<topic>.md          On demand    trigger: transfer of writing, unfinished session or rule-document review
    reviews/YYYY-MM-DD-<topic>.md           On demand    evidence and review record for bounded work without a plan (§8)
  worklog/
    INDEX.md                                On demand    trigger: the first worklog report; one row per report
    YYYY-MM-DD-<topic>.md                   On demand    trigger: a meaningful outcome (agent-collaboration.md §10)
  08-research/
    evaluations/<topic>.md                  On demand    trigger: a non-trivial comparison feeds an ADR
    spikes/<topic>.md                       On demand    trigger: a time-boxed experiment runs
  _templates/                               Now          templates for Now docs + feature spec, plan, ADR, handoff, worklog
  _drafts/                                  Now          proposals that have no final home yet
```
- **Split rule:** a document nearing 500 lines is split by AREA into a folder. One index file in that folder keeps ownership.
- **`_drafts/`:** holds only proposals with no final home. Specs, plans and handoffs are created at their final path with `Status: Draft`. A file leaves `_drafts/` when it is approved (moved) or rejected (deleted).

## 5. Ownership
Each kind of information has exactly one owner. Other documents link to it and never restate it.

| Document | Owns | Depends on | Consumers | Update trigger | Gate |
|---|---|---|---|---|---|
| AGENTS.md | Shared agent behaviour, harness skill per stage, navigation, verified repo facts | this file | Every agent session | Workflow change | Full |
| CLAUDE.md | Claude Code-only settings, skills and tools | AGENTS.md | Claude Code sessions | Claude Code change | Full |
| agent-collaboration.md | Roles, ownership, handoff and review protocol between agents | AGENTS.md | Every multi-agent task | Protocol change | Light |
| agent-orchestration.md | Orchestrated Mode: activation, authority, Task Brief and Worker Result, escalation, recovery | AGENTS.md, agent-collaboration.md | Orchestrators and workers in Orchestrated Mode | Orchestration change | Full |
| docs/README.md | Document rules | — | All authors | Rule change | Full |
| constraints.md | Imposed limits | — | PRD, ADRs | Limit change | Light |
| glossary.md | Terms | — | All docs | New or changed term | Light |
| PRD.md | Vision, personas, journeys, scope, priorities, metrics | constraints, glossary | SRS, specs, roadmap | Scope or priority change | Full |
| SRS.md | Actors, NFRs, external interfaces, cross-cutting rules | PRD, ADRs | Specs, architecture | New actor, NFR or rule | Full |
| SRS ID registry | AREA codes, next free requirement IDs | — | Spec authors | New ID | Living; new AREA code: Light |
| features/*.md | FR, BR, UC, AC of one feature | PRD, SRS, glossary | Plans, tests, design | Behaviour change | Full |
| ADR-nnnn | Rationale and chosen mechanism of one decision | research | Everyone | New decision | Full |
| overview.md | Containers, module structure | ADRs | Plans | Structure change | Light |
| domain-model.md | Aggregates, entities, relationships | glossary, specs | Plans, database | Entity change | Light |
| security-model.md | Roles, permissions, tenant boundaries | SRS, specs, ADRs | Plans, security-guidelines | Role or permission change | Full |
| database/*.md | Data conventions, ERD | domain-model, ADRs | Plans, migrations | Convention or entity change | Light |
| api/conventions.md | Error response format, API conventions | API conventions ADR | error-handling, frontend | Convention change | Light |
| 04-design/* | UI rules, flows, wireframes | frontend ADR, specs | Frontend work | Design change | Light |
| 05-planning/README.md | PLAN-ID registry | — | Plan authors | New plan | Living |
| roadmap.md | Milestone sequence and rationale | PRD, GitHub milestones | status, plans | Sequence change | Light |
| plans/*.md | Technical approach, tasks, review, evidence | spec, ADRs, architecture | Implementation | Plan change | Full; checkboxes and evidence: Living |
| Other 06-engineering/* | Engineering conventions | ADRs, security-model | Implementation, review | Convention change | Light |
| _templates/ | Document templates | README, AGENTS.md | All authors | Document type or rule change | Light |
| status.md | Current snapshot | plans, roadmap | Every session | End of every task | Living |
| handoffs/*.md | Session narrative | status | Next session | Transfer, unfinished session or rule review | Living |
| reviews/*.md | Planless bounded work: verification and review record | issue, AC if applicable | Reviewers, Project Owner | Bounded work without a plan | Living |
| worklog/*.md, INDEX.md | Educational outcome reports; summaries that link their sources, no authority of their own | status, handoffs, plans, specs, ADRs, git | Project Owner, later sessions | Meaningful outcome | Living |
| 08-research/* | Evidence with sources | — | ADRs, specs | Research done | Living |

**Owned outside `docs/`:**
- Change history: git. There is no changelog until a first release exists.
- Backlog and board: GitHub Issues and GitHub Projects in `nhatkhanhisme/MerchantHub`.
- Milestone list, dates and membership: GitHub milestones. `roadmap.md` links to them.
- Endpoints: the springdoc-generated OpenAPI document. `api/` holds conventions only.
- Schema: Flyway migrations. `database/` holds conventions and the ERD only.

**Ownership chains:** each link cites the one before it and never restates it.
- Persona (PRD) → actor (SRS) → role (security-model).
- Cross-cutting rule (SRS) → mechanism (ADR) → conventions (database, api docs).
- BR (spec) → invariant (domain-model).

**Content boundaries:**
- A feature spec's normative content is FR, BR, UC and AC. Technical ideas from brainstorming go in its final "Notes for planning (non-normative)" section; writing-plans moves them into the plan's "Technical approach (draft)" section and deletes the spec section. The plan owns the technical approach.
- An ADR is the only place a decision and its rationale live.
- `status.md` links to issues and the board; it never copies them.

## 6. Naming and IDs
- **File names:** ID-based, no dates: `<AREA>-<name>.md`, `<PLAN-ID>-<name>.md`, `ADR-nnnn-<title>.md`. Dates go in each file's metadata block. Exceptions: handoffs, worklog reports and bounded-work review records are dated, and research notes use a topic slug.
- **ID form:** `<TYPE>-<AREA>-<nn>`. Types: `FR`, `BR`, `UC`, `AC`, `NFR` (AREA `SYS` for system-wide), `PLAN`. Tasks are `TASK-<AREA>-<plan nn>-<nn>` (e.g. `TASK-ORD-01-03`). ADRs are `ADR-nnnn`; the first is `ADR-0001` and the next is the highest existing + 1. There is no ADR registry. Planning labels (for example in `status.md`) are not IDs.
- **Registries:**
  - `02-requirements/SRS.md` holds the AREA codes and the next free FR, BR, UC, AC and NFR number per area.
  - `05-planning/README.md` holds the next free PLAN number per area.
  - An AREA code is registered before its first file is created.
- **Stability:**
  - IDs are never reused. A removed item keeps its ID with status `Retired`.
  - A changed AC gets a new ID, and the old one is retired.
  - A new ID and its registry bump go in the same commit.
  - Only one branch at a time edits a registry.

## 7. Traceability
- Every FR, BR and UC maps to at least one AC. The spec reviewer checks this.
- A plan lists the AC IDs it satisfies, and links its spec and its GitHub issue.
- A spec links its GitHub issues.
- Tests cite AC IDs in `@DisplayName("AC-<AREA>-<nn>: …")`. Frontend browser tests follow the same rule.
- Before a plan is marked Implemented, every AC it lists appears in at least one passing test (a grep over the test sources).

## 8. Workflow: document states per stage
AGENTS.md maps each stage to its harness skill. This table owns what happens to documents.

| Stage | Document change | Gate |
|---|---|---|
| Discovery | AREA registered; spec created at its final path: Draft | — |
| Spec review | Draft → In Review; findings in the Review section, labelled by reviewer | Findings resolved or answered |
| Spec approval | → Approved | **Gate 1**: Project Owner |
| Planning | Plan: Draft, with "Technical approach (draft)"; new ADRs: Proposed | Spec Approved |
| Plan review | Plan → In Review; its ADRs stay Proposed. Findings go in the Review section of the document they concern (plan or ADR); the plan links its ADRs | Findings resolved |
| Plan approval | Plan → Approved; each listed ADR accepted explicitly | **Gate 2**: Project Owner |
| Implementation | Task checkboxes and one PR per task referencing the plan's issue; bounded AC fixes and behaviour-preserving refactors follow routing below | Plan Approved, except the two cases below |
| Verification | Evidence recorded in the plan, or the record below for bounded work without a plan | §7 check passes where applicable |
| Docs sync | Affected documents updated, or "none" stated; status.md updated | Before finish |
| Finish | Plan and spec statuses per §2 | **Gate 3**: the Project Owner merges |

**Tracking:** one GitHub issue per plan. Tasks are checkboxes in the plan.

**Status sync:** the session that changes a fact recorded in status.md updates status.md in that same session; a branch writer under a parallel claim hands the update to the main-checkout writer instead (`docs/06-engineering/agent-collaboration.md` §4).

### Change-type routing
| Change type | Documents | Gates |
|---|---|---|
| New feature or behaviour change | spec (new or revised) → plan | 1, 2, 3 |
| Bounded bug restoring an Approved AC | issue; regression test citing the Approved AC and verification evidence; no separate implementation plan | code review, 3 |
| Bug: the AC itself is wrong or missing | clarify and revise the spec first, then route the fix | 1, then applicable fix gates |
| Bounded refactor preserving behaviour, public contracts, schema and security, with no new dependencies | issue; regression evidence; no separate implementation plan | code review, 3 |
| Dependency, build or config change | issue; ADR if it changes an architecture decision | ADR gate if any; code review, 3 |
| Architecture decision outside a plan | ADR | Full |
| Docs-only change | per the document's gate class | per class |

The only implementation-plan exceptions are bounded fixes restoring an Approved AC and bounded refactors preserving behaviour, public contracts, schema and security without new dependencies. They do not cover sensitive changes, new behaviour or architectural risk. Other application changes require an Approved plan. Follow the limits and stop conditions in `AGENTS.md` §4; an undecided refactor boundary is referred to the Project Owner. Issue and integration requirements still apply; GitHub writes require authorization.

For bounded work without a plan, create a tracked Living record at `docs/07-progress/reviews/YYYY-MM-DD-<topic>.md` and link it from `status.md`. Identify the issue, scope, applicable AC, review base and owner; record verification commands, results and gaps, and a Review table (`Reviewer | Finding | Resolution`) with findings, resolutions and independent re-review where required. The reviewer records findings and the implementer records resolutions. Carry the record with the work through review and integration. The Project Owner may authorize issue or PR updates separately; unavailable authorization does not replace the tracked record or authorize external writes.

## 9. Bootstrap order (before the first feature)
1. This file, CLAUDE.md v1 and `07-progress/status.md`. Progress against this list lives in `status.md`.
2. `_templates/`.
3. `constraints.md`.
4. `PRD.md`, with `glossary.md` co-drafted.
5. Foundation ADRs, each Proposed until the Project Owner accepts:
   - backend architecture style
   - frontend stack
   - frontend repo layout
   - multi-tenancy mechanism
   - authentication approach
   - API conventions (error format, versioning, pagination)
   - hosting
   - timezone handling
6. `SRS.md` with the ID registry. Values that depend on an open ADR are written `TBD (ADR-nnnn)`.
7. On demand: `roadmap.md` when there is more than one milestone; `overview.md`, `testing-strategy.md` and `05-planning/README.md` before the first plan.
8. First feature.

**On demand ADRs**, created when a feature needs them: realtime transport, payment provider, AI provider, async processing.
