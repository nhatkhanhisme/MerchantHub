# Status

| Field | Value |
|---|---|
| Class | Living (see `docs/README.md` §2) |
| Updated | 2026-12-17 |
| Latest handoff | [Agent system baseline](handoffs/2026-12-17-agent-system-baseline.md) |

## Phase
Foundation and pre-implementation planning. No application code.

## Active work
- **Branch:** `docs/prd`, stacked on `chore/agent-infra` and `docs/foundation`. Local only.
- **Task:** prepare the approved baseline for integration into `develop`.
- **Plan:** docs only, routed under `docs/README.md` §8.
- **Owner:** none pending integration decisions by the Project Owner.
- **Review base:** `55736fa` for the v2 rules. Round 5 on `ed9e284..55736fa` was Ready. See the [findings and resolutions](handoffs/2026-12-16-v2-rules-review.md).

## Ruleset v2 approval
The Project Owner approved the following package on 2026-12-17 at `c97fda4`. The package version is distinct from the document versions.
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
- Confirm the integration sequence and assign the writer for the next topic branch from updated `develop`.
- Separately, decide the F1–F8 foundation ADR list, branch and writer. Claude proposed it and Codex reviewed it in chat. Compare complete configurations for F1 (architecture, packages and enforcement) and F6 (protocol, tokens, credentials and sessions). No ADR has been drafted or accepted.

## Next action
Review the integration options in the latest handoff before publishing branches or opening PRs. Preserve the approved rule text as the baseline for the privacy revision.
