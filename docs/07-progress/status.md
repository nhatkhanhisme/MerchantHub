# Status

| Field | Value |
|---|---|
| Class | Living (see `docs/README.md` §2) |
| Updated | 2026-12-17 |
| Latest handoff | [Phase 1 privacy review resolutions](handoffs/2026-12-17-agent-privacy-review.md) |

## Phase
Foundation and pre-implementation planning. No application code.

## Active work
- **Branch:** `codex/agent-privacy` from `develop` at `bc6fc01` (PR #2). Local only.
- **Task:** Phase 1 draft for role-based attribution in shared instructions, skills and templates.
- **Plan:** docs and workflow guidance only, routed under `docs/README.md` §8.
- **Owner:** none pending assignment of an independent reviewer by the Project Owner. Codex (Implementer) addressed the findings.
- **Review base:** `9541e5d`. Review the revision commit against this base; the original review covered `bc6fc01..9541e5d`. The revision remains Draft pending independent re-review.
- **Gates:** Full for `AGENTS.md`, `CLAUDE.md` and `docs/README.md`. Light for the collaboration protocol and nine templates. Include both shared skills in review. The approved v2 ruleset remains in force.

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
- Assign an independent reviewer for the committed privacy revision.
- Separately, decide the F1–F8 foundation ADR list, branch and writer. Claude proposed it and Codex reviewed it in chat. Compare complete configurations for F1 (architecture, packages and enforcement) and F6 (protocol, tokens, credentials and sessions). No ADR has been drafted or accepted.

## Next action
Arrange independent re-review of `9541e5d..HEAD` before requesting Phase 1 approval.
