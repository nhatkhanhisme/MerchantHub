# Status

| Field | Value |
|---|---|
| Class | Living (see `docs/README.md` §2) |
| Updated | 2026-12-18 |
| Latest handoff | [Phase 3 review record](handoffs/2026-12-18-status-and-handoff-review.md), open; the [Draft handoff](handoffs/2026-12-18-status-and-handoff.md) is closed |

## Phase
Foundation and pre-implementation planning. No application code.

## Active work
- **Branch:** `docs/status-and-handoff` from `develop` at `2cda222` (Phase 2 squash merge, PR #4). Local only.
- **Task:** Phase 3, status and handoff rules. Draft, docs only; no plan (docs-only change under `docs/README.md` §8).
- **Owner:** Claude Code (Draft writer), Task Owner and writer; pauses after each commit until the verdict arrives. Planner: Hermes. Approver: Project Owner.
- **Reviewer:** Codex (read-only, independent).
- **Review base:** `2cda222`. Round 1 reviewed `2cda222..dd94a18`, Round 2 reviewed `dd94a18..8740cd6`; Round 3 reviewed `8740cd6..e04a33e`; all NOT READY. Round 4 final review of `e04a33e..bd1d452` (cumulative `2cda222..bd1d452`): **READY**, Critical 0, Important 0, Minor 0, Blocked 0 (Codex, 2026-12-18).
- **Working tree:** clean at the correction commit.

## Decisions in force
- **Gates:** `AGENTS.md` (v4) and `docs/README.md` (v5) are In Review (Full gate); `docs/06-engineering/agent-collaboration.md`, the templates and the skill stay Draft (Light gate). Nothing is approved until the Project Owner decides after review.
- **B1 (2026-12-18):** current role assignments stay throughout the infrastructure refactor and existing reviews remain valid. The post-refactor split (Hermes orchestrates, reviews and reports; Claude Code plans; Codex implements; the Project Owner decides and approves) is future Phase 5 direction, not active policy. See the [cross-review record](handoffs/2026-12-18-portable-shared-rules-cross-review.md).
- **B2 (2026-12-18):** during the refactor Hermes may plan, independently review and manage the roadmap when directly assigned. Autonomous worker delegation, scope expansion, permission changes and self-approval remain unauthorized. The orchestration model stays inactive until the refactor is completed, validated and approved.

## Approval record
| Package | Approved | Scope | Evidence |
|---|---|---|---|
| Phase 2 | 2026-12-18 at `a84db37`; PR #4 → `2cda222` | Full: `AGENTS.md` v3, `CLAUDE.md` v4, `docs/README.md` v4. Light: `agent-collaboration.md`, `_templates/plan.md` | [Final review](handoffs/2026-12-18-portable-shared-rules-final-review.md) |
| Phase 1 | 2026-12-17 at `adf8cee`; PR #3 → `16520c2` | Full: `AGENTS.md` v2, `CLAUDE.md` v3, `docs/README.md` v3. Light: `agent-collaboration.md`, nine templates (status fields describe future documents). Skills `cross-review`, `handoff` | [Final review](handoffs/2026-12-17-agent-privacy-final-review.md), [review](handoffs/2026-12-17-agent-privacy-review.md) |
| Ruleset v2 | 2026-12-17 at `c97fda4` | Full: `AGENTS.md` v1, `CLAUDE.md` v2, `docs/README.md` v2. Light: `agent-collaboration.md`, six templates | [v2 review](handoffs/2026-12-16-v2-rules-review.md) |

## Bootstrap progress (`docs/README.md` §9)
| Step | Item | State |
|---|---|---|
| 1 | `docs/README.md`, CLAUDE.md v1, this file | Done (README and CLAUDE.md Approved 2026-12-13) |
| 2 | `docs/_templates/` | Done (approved 2026-12-14) |
| 3 | `constraints.md` | Done (approved 2026-12-14) |
| 4 | `PRD.md` + `glossary.md` | Done; approved by the Project Owner 2026-12-16 after round 3 review |
| 5 | Foundation ADRs | In planning: F1-F8 list proposed and reviewed in chat; list awaiting the Project Owner’s decision; no ADR drafted or accepted |
| 6 | `SRS.md` with ID registry | Not started |
| 7 | On-demand docs before the first plan | Not started |
| 8 | First feature | Not started |

## Blockers
None for the PRD and glossary. Deferred technical questions, not blockers for approval: backend architecture style (foundation ADR), payment provider (payment-provider ADR), suspended-workspace behaviour (platform admin spec, only if that Could row is built).

## Pending decisions
- Phase 3 approval (Project Owner), pending after the READY verdict.
- Separately, decide the F1–F8 foundation ADR list, branch and writer. Claude proposed it and Codex reviewed it in chat. Compare complete configurations for F1 (architecture, packages and enforcement) and F6 (protocol, tokens, credentials and sessions). No ADR has been drafted or accepted.

## Next action
The Project Owner decides approval of Phase 3, using the [review record](handoffs/2026-12-18-status-and-handoff-review.md) (open until that decision). Reviewed tip `bd1d452`; the preparation commit after it changes status metadata only. Do not start Phase 4.
