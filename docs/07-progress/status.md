# Status

| Field | Value |
|---|---|
| Class | Living (see `docs/README.md` §2) |
| Updated | 2026-12-18 |
| Latest handoff | [Phase 2 final review](handoffs/2026-12-18-portable-shared-rules-final-review.md) |

## Phase
Foundation and pre-implementation planning. No application code.

## Active work
- **Branch:** Phase 2 source `docs/portable-shared-rules` from `develop` at `16520c2`.
- **Task:** Phase 2 portable shared rules approved. Phase 3 (status and handoff) starts in a new session only.
- **Plan:** docs and workflow guidance only, routed under `docs/README.md` §8.
- **Owner:** none assigned for Phase 3.
- **Review base:** `3132082`; Claude Code (Reviewer) re-reviewed through `8e5e6f2`. Codex (Implementer) made the preliminary fixes; Hermes (Reviewer) independently verified both Important resolutions.

## Phase 2 approval
On 2026-12-18 the Project Owner approved the full revision recorded at `a84db37` after the [final review and resolutions](handoffs/2026-12-18-portable-shared-rules-final-review.md), and authorized publication and squash merge into `develop`.
- **Full gate:** `AGENTS.md` v3, `CLAUDE.md` v4 and `docs/README.md` v4.
- **Light gate:** `docs/06-engineering/agent-collaboration.md` and `docs/_templates/plan.md`. The template's Full gate describes plans created from it.
- **B2 decision (2026-12-18):** During the infrastructure refactor, the Project Owner authorizes Hermes to plan, independently review and manage the roadmap when directly assigned. Autonomous worker delegation, scope expansion, permission changes and self-approval remain unauthorized. The future orchestration model stays inactive until the refactor is completed, validated and approved.

## Phase 1 approval
PR #3 squash-merged `689204e` into `develop` as `16520c2` after separate authorization. See the [final review](handoffs/2026-12-17-agent-privacy-final-review.md) and [original review and resolutions](handoffs/2026-12-17-agent-privacy-review.md).

After the final review, the Project Owner approved the entire Phase 1 snapshot at `adf8cee` on 2026-12-17 and authorized one local approval commit only.
- **Full gate:** `AGENTS.md` v2, `CLAUDE.md` v3 and `docs/README.md` v3.
- **Light gate:** `docs/06-engineering/agent-collaboration.md` and all nine templates in `docs/_templates/` at that snapshot. Template status fields still describe future documents.
- **Shared skills:** `cross-review` and `handoff` in `.agents/skills/`.

## Ruleset v2 approval
See the [v2 review record](handoffs/2026-12-16-v2-rules-review.md). The Project Owner approved the following package on 2026-12-17 at `c97fda4`. The package version is distinct from the document versions.
- **Full gate:** `AGENTS.md` v1, `CLAUDE.md` v2 and `docs/README.md` v2.
- **Light gate:** `docs/06-engineering/agent-collaboration.md` and the `adr`, `feature-spec`, `plan`, `prd`, `srs` and `status` templates in `docs/_templates/`. Template status fields describe future documents.
- The Project Owner still coordinates agents. Delegation through Hermes requires a separate revision.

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
- Separately, decide the F1–F8 foundation ADR list, branch and writer. Claude proposed it and Codex reviewed it in chat. Compare complete configurations for F1 (architecture, packages and enforcement) and F6 (protocol, tokens, credentials and sessions). No ADR has been drafted or accepted.

## Next action
Next session: verify the Phase 2 squash merge on `develop` and use that baseline, not the old review base. Review status and handoff triggers, recovery and ownership without losing review or decision evidence. Confirm the assignment before writing.
