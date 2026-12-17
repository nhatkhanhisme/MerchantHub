# Handoff: agent system baseline

| Field | Value |
|---|---|
| Class | Living |
| Date | 2026-12-17 |
| Branch | `docs/prd` on `chore/agent-infra`, local only |
| From → to | Codex (Planner) → next session |
| Role requested | Planner |
| Status snapshot | [Status](../status.md) |

## Objective
Record the Project Owner's v2 approval and prepare for a separate privacy revision.

## Done
- Checked the reviewed text against `55736fa` and recorded approval of the package at `c97fda4`.
- Checked local ancestry and remote heads. At inspection, origin had `develop` at `2e7e9a5` and `docs/foundation` at `55dfd79`. No open PRs were listed. The next two branches were local only.

## Files changed
- `AGENTS.md`, `CLAUDE.md`, `docs/README.md` and `docs/06-engineering/agent-collaboration.md` record approval metadata.
- `docs/07-progress/status.md` records the exact package, including six templates. Their sample lifecycle fields stay unchanged.

## Verification
- `git diff 55736fa..c97fda4` on the ten package files showed only three Draft to In Review transitions.
- `git diff --check` reported no whitespace errors. Docs only, no project verification command.

## Decisions
See [ruleset v2 approval](../status.md#ruleset-v2-approval) and the [review record](2026-12-16-v2-rules-review.md). Only the local approval commit was authorized.

## Next
1. Recheck remote refs and obtain the Project Owner's integration decision. Stop before any push, PR or merge without specific authorization.
2. Integrate foundation first. For the next units, use fresh topic branches from updated `develop` and compare scoped content after each squash.
3. Prefer the final approved infrastructure files from the approval snapshot over the obsolete Draft at `4f7c83d`. Separate the product documents and their review history. Reconcile shared status and handoff links in each unit. Alternatively, request approval for a combined remaining snapshot.
4. Once the baseline is integrated, start the privacy revision on a fresh branch from `develop`. Keep worker delegation, permissions and historical note changes out of that revision.

## Open items
- The Project Owner chooses the integration route and writer. Foundation ADR decisions remain separate.

## Cautions for the next session
A squash changes ancestry. Compare the actual trees and retain the original branches. Do not replay the complete stacked history or assume earlier approval authorizes future changes.
