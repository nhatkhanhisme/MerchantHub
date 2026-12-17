# Handoff: Phase 1 privacy review

| Field | Value |
|---|---|
| Class | Living (see `docs/README.md` §2) |
| Date | 2026-12-17 |
| Branch | `codex/agent-privacy` from `develop` at `bc6fc01`, local only |
| From → to | Codex (Implementer) → next independent review session |
| Role requested | Reviewer |
| Status snapshot | [Status](../status.md) |

## Objective
Review role-based attribution and privacy guidance for new agent messages and shared material.

## Done
- Confirmed that PR #2 reached `origin/develop` via merge commit `bc6fc01`. Its tree matches the approved snapshot `d00495f`.
- Prepared a separate draft. The [approved ruleset](../status.md#ruleset-v2-approval) remains in force pending review and approval.

## Files changed
- `AGENTS.md` §10 defines how to address the user, distinguish authority from task ownership and protect personal information.
- `CLAUDE.md`, `docs/README.md`, the collaboration protocol, both shared skills and all nine templates use role-based attribution.
- `docs/07-progress/status.md` records the review base and scope.

## Verification
- `git diff --exit-code d00495f origin/develop` returned 0.
- The known standalone personal name occurred 68 times in 15 active files before editing. The updated sources contain no such matches. Repository identifiers remain intact.
- Docs and skill instructions only. No project verification command exists for docs.

## Decisions
The Project Owner authorized one local draft commit. No push or PR was authorized.

## Next
After assignment by the Project Owner, review the first draft commit on this branch against `bc6fc01`. Check approval authority, attribution, template output, skill consistency and privacy scope. Report findings and verdict in chat. Stop before edits.

## Open items
Independent review and Project Owner approval are pending. The writer records rule findings and resolutions in a linked review handoff before approval.

## Cautions for the next session
Keep the three approved foundation and product documents, historical handoffs, Git history, technical identifiers and permission settings intact. Hermes delegation is outside this draft.
