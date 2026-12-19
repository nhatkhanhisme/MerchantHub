# Handoff: Phase 3 status and handoff

| Field | Value |
|---|---|
| Class | Living |
| Date | 2026-12-18 |
| Branch | `docs/status-and-handoff` from `develop` at `2cda222`, local only |
| From → to | Claude Code (Draft writer) → Codex (Reviewer) |
| Role requested | Reviewer: independent read-only review |
| Base / HEAD | `2cda222` / the Draft commit (the first commit on the branch) |
| Working tree | Clean at the Draft commit |
| Status snapshot | [status.md](../status.md) |

## Objective
Make `status.md` a concise current snapshot and handoffs reliable for tool switches, unfinished sessions and recovery without chat history. Planner: Hermes. Approver: Project Owner.

## Done
- Split Task Owner, writer and reviewer; review is read-only (`agent-collaboration.md` §1, §3).
- Added the transfer table (§8) and the recovery check (§9): staged, unstaged and untracked work, stale handoffs, squash merges, interrupted sessions.
- Made the rule-document review record one open handoff per unit (`docs/README.md` §2, `agent-collaboration.md` §6, §7).
- Mirrored the rules in `AGENTS.md` §2, §8, the `handoff` skill (with a no-skill fallback) and both templates.
- Compacted `status.md`; recorded B1 there, which it lacked; kept B2 and every approval link in an approval table.

## Files changed
`AGENTS.md` (v4 Draft), `docs/README.md` (v5 Draft), `docs/06-engineering/agent-collaboration.md` (Draft), `.agents/skills/handoff/SKILL.md`, `docs/_templates/status.md`, `docs/_templates/handoff.md`, `docs/07-progress/status.md`, this file.

## Verification
Docs only: no verification command exists. Checks run are listed in the chat report; none counts as an approval.

## Decisions
B1 and B2: [status.md](../status.md), [cross-review record](2026-12-18-portable-shared-rules-cross-review.md). No new decision is made here.

## Next
- Review `2cda222..<Draft commit>` with the docs checklist. Stop at the verdict; the writer records findings below.
- Out of scope: Phase 4 worklogs, orchestration, permissions, tool configuration, historical handoff rewrites.

## Review
| Reviewer | Finding | Resolution |
|---|---|---|
| Codex (Reviewer) | Pending | Pending |

## Open items
- Whether a cross-tool review round after the first needs a new handoff or only `status.md`: drafted as "one open file per unit". `[Assumption]` pending review.

## Cautions for the next session
- `AGENTS.md` and `docs/README.md` are Full gate: the Project Owner approves only after this review.
- Record Hermes, Codex and Claude Code by tool and role only.
