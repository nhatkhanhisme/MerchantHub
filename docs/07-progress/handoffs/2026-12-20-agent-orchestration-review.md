# Handoff: Phase 5 review record

| Field | Value |
|---|---|
| Class | Living |
| State | Open |
| Date | 2026-12-20 |
| Branch | `docs/agent-orchestration` from `develop` at `5652190`, local only |
| From → to | Claude Code (Draft writer) → Codex (Reviewer) |
| Role requested | Reviewer: independent read-only review of the committed Draft range |
| Base / HEAD | `5652190` / the Draft commit (branch tip) |
| Working tree | Clean at the Draft commit |
| Status snapshot | [status.md](../status.md) |

Opened under the Approved Phase 4 rules at `5652190`, which govern this revision; the Draft cannot authorize its own adoption. In scope: `AGENTS.md` v6, `docs/README.md` v7 and the new `agent-orchestration.md` (Full gate, Draft; agent review required); `agent-collaboration.md` and `_templates/status.md` (Light gate, Draft); the shared `cross-review` skill (no gate class of its own; listed for explicit consideration in the approval set). `status.md` and this record are Living. No worklog: a Draft is not a meaningful outcome (`agent-collaboration.md` §10).

## Objective
Define a minimal, portable orchestration protocol, without activating it: Direct Mode stays the default and complete workflow; Orchestrated Mode applies only under the conditions in [agent-orchestration.md](../../06-engineering/agent-orchestration.md) §2. B1 and B2 in [status.md](../status.md) stay in force.

## Draft
Claude Code (Draft writer), 2026-12-20, start HEAD `5652190`, clean tree, after the recovery check (`agent-collaboration.md` §9): the pre-publication `status.md` named `docs/worklogs`; PR #6 is merged as `5652190`, and `git diff docs/worklogs develop` is empty, so `5652190` is the base and the merged branch was not resumed.

Design choices, for review:
- Authority is the intersection of rules, explicit authorization, task scope and enforced runtime permissions; a Task Brief conveys authority and never creates it (`agent-orchestration.md` §3).
- Both contracts are plain Markdown inside the protocol and are not persisted on their own; durable content goes into existing records (§5). No template, registry or per-worker record.
- Activation needs an Approved protocol, explicit per-task authorization, Observed execution paths and a `status.md` Mode line (§2). Capability evidence and tool versions live in validation records, not in rules (§9).
- Writing transfers: the outgoing writer records the transfer and stops; the incoming writer verifies before writing and never grants itself writing (`agent-collaboration.md` §1). This replaces §8 wording in which the next agent set Writer itself.
- Reviewers enter findings in a Review section only with explicit authorization, otherwise report them and edit nothing (`agent-collaboration.md` §6, `cross-review`).
- The generic `06-engineering/*` ownership row now reads "Other", so the Full gate of `agent-orchestration.md` does not conflict with it (`docs/README.md` §5).

Static scenarios (walkthrough by reading, not runtime pilots). Section numbers refer to `agent-orchestration.md` unless marked; "collab" is `agent-collaboration.md`.

| # | Case | Expected action, owner and boundary | Stop or evidence | Result |
|---|---|---|---|---|
| 1 | Direct Mode, no Hermes or personal plugins | Project Owner assigns; no brief or result (§1); manual fallbacks (`AGENTS.md` §7) | Existing gates only | Pass |
| 2 | Approved protocol, no delegation authorization | §2 condition 2 fails; task stays Direct | No dispatch | Pass |
| 3 | Worker asks for an out-of-scope action | Worker does not act, returns it under Remaining; orchestrator proceeds only within existing authorization (§§3, 6) | Escalate | Pass |
| 4 | Completed result without evidence | Not relied on until verified (§4 step 6); orchestrator inspects or re-runs (§9) | No completion claim; gap stated | Pass |
| 5 | Reviewer authored the artifact | Stop; assign another reviewer (§7, `cross-review`) | No review by the author | Pass |
| 6 | Writing transfer, Owner unchanged | Outgoing writer sets Writer and stops; incoming verifies first (collab §1) | Writer line, handoff | Pass |
| 7 | Two writers on overlapping files | Never parallel (§8, collab §4); run sequentially | No dispatch | Pass |
| 8 | Timeout, worker may be active | Treat as active; no writer on its paths; preserve, reconcile (§8) | Confirmed stop before resuming | Pass |
| 9 | Interrupted work, no chat history | Recovery from Git, `status.md` Mode line and records (§8, collab §9) | Stale claim confirmed by the Project Owner | Pass |
| 10 | Optional tool or skill missing | Direct fallback or manual procedure (§8, `AGENTS.md` §7) | Gates unchanged | Pass |
| 11 | Routine Minor corrections | Proceed under existing authorization (§§3, 7) | Recorded per collab §6 | Pass |
| 12 | Meaningful outcome | One worklog and one index row (§10, collab §10) | Row matches report | Pass; none created for this Draft |

## Verification
Executed by Claude Code, 2026-12-20, before the Draft commit (new files marked intent-to-add):
- Baseline: `develop` = `origin/develop` = `5652190`, clean tree; PR #6 merged at `5652190`; `docs/worklogs` tip `b58d33f`; `git diff docs/worklogs develop` empty.
- `git diff --check`: exit 0. Size before this section was filled: 8 paths, +197/-29 (226 changed lines, limit 300); longest file `docs/README.md`, 228 lines (limit 500).
- Relative links in the 8 changed files: 13 checked, 0 broken (template placeholders excluded).
- `cross-review` frontmatter parses with PyYAML; `.claude/skills/cross-review` and `.claude/skills/handoff` resolve to `.agents/skills/`.
- Privacy grep on added lines (personal names, e-mail, local paths): no match.

Walkthrough only: the 12 scenarios above; consistency of the Writer rule across `agent-collaboration.md` §§1, 8 and the `handoff` skill (step 4: the writer of the handoff sets Writer); gate classes against `docs/README.md` §§2, 5.

Not run: application tests (no code changed), any runtime or orchestration pilot, any documentation verification command (none exists), independent review.

## Next
- Codex reviews the Draft range read-only from the Reviewer line and Review base in `status.md`, when the Project Owner relays the assignment. Out of scope: approval, push, PR, merge, delegation, runtime pilots (Phases 6 to 8).
