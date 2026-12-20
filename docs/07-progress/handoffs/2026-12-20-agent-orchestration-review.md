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

## Round 1
Codex (Reviewer, cross-review using the Approved procedure at `5652190`), 2026-12-20, `5652190..fb612f2`. Original verdict: **NOT READY** (Critical 0, Important 6, Minor 1, Blocked 0). Hermes (Planner) verified all seven findings. Resolutions are the writer's claim, pending re-review. Locations refer to `agent-orchestration.md` at `fb612f2` unless stated.

| Reviewer | Finding | Resolution |
|---|---|---|
| Codex (Reviewer, cross-review), 2026-12-20 | R1-01 Important, line 18: activation omits the B2 prerequisite (refactor completed, validated and approved) and does not separate validation pilots from operational delegation. | Claude Code (Draft writer): §2 separates protocol approval, a separately authorized, bounded validation pilot (needs no activation, grants none) and operational authorization, whose condition 1 now carries B2. |
| Codex (Reviewer, cross-review), 2026-12-20 | R1-02 Important, line 41: the orchestrator assigns the effective writer, while `agent-collaboration.md:15` requires the Project Owner's assignment for writing transfers. | Claude Code (Draft writer): §3 adds four separate grants (dispatch, writer selection, transfer, commit), none implying another; §4 step 4 selects a writer only under a grant. `agent-collaboration.md` §1 and §3 step 1 admit an orchestrator's grant; transfer sequence, commit authorization and the Direct Mode assignment are unchanged. `AGENTS.md` §8 and the `handoff` skill already say "the assignment"; no edit needed. |
| Codex (Reviewer, cross-review), 2026-12-20 | R1-03 Important, lines 27, 33, 45: deactivation has the orchestrator record Direct without writing authority. | Claude Code (Draft writer): §2 "Recording a change": the Project Owner or orchestrator initiates; the effective writer records, the orchestrator only if it is that writer; with none available the change is reported as pending and nobody takes over the stale claim (`agent-collaboration.md` §9 step 5). Withdrawn authority stops operations at once; a stale Mode line never restores it. |
| Codex (Reviewer, cross-review), 2026-12-20 | R1-04 Important, lines 25, 88: suspension stops dispatch but does not contain running workers. | Claude Code (Draft writer): suspension contains affected workers through §8, which now covers suspension, cancellation and deactivation; step 2: a cancellation request, timeout or lost connection does not prove termination; step 4 reconciles actual effects before resuming or transferring. |
| Codex (Reviewer, cross-review), 2026-12-20 | R1-05 Important, lines 49, 95: an orchestrator lost after dispatch leaves too little to reconstruct the assignment. | Claude Code (Draft writer): §10 requires the in-flight fields in existing owning records, directly or by reference, before each writing dispatch, recorded by the authorized effective writer; otherwise no dispatch. Read-only dispatch needs no new record and gains no write permission. No registry, per-worker file or brief copy; handoff triggers unchanged. |
| Codex (Reviewer, cross-review), 2026-12-20 | R1-06 Important, line 87: separate-branch writers cannot be effective writers through a `status.md` only the main checkout edits. | Claude Code (Draft writer): `agent-collaboration.md` §4 "Parallel claims": recorded in `status.md` by the main-checkout writer, verified by each branch writer before writing; shared records serialized by that writer; integration in recorded order with reconciliation; `AGENTS.md` §4 limits apply to the task total; otherwise sequential. |
| Codex (Reviewer, cross-review), 2026-12-20 | R1-07 Minor, line 35: "gate moves and approvals" reserves the move to In Review. | Claude Code (Draft writer): §3 reserves only the decisions `docs/README.md` §2 assigns to the Project Owner and keeps authorized agent preparation of In Review. |

Codex's scenario assessment at `fb612f2`: 1, 3, 5, 11, 12 passed; 2, 4, 10 conditional; 6 insufficient for orchestrator-selected transfers; 7 passed for overlapping paths but did not establish distinct parallel claims; 8 passed for timeouts; 9 insufficient after an interrupted dispatch. Additional reviewer cases: authorization withdrawn with an active worker, an out-of-scope worker still running, orchestrator loss after dispatch, separate writers needing the same status record. The stale-claim confirmation (`agent-collaboration.md` §9 step 5) is inherited, not a finding, and is preserved.

Round 1 correction (Claude Code, 2026-12-20, start HEAD `fb612f2`, clean tree). Walkthrough by reading, not runtime. The 12 original scenarios re-walked: 2 now fails activation on §2 condition 1 while B2 applies; 6 is covered by §3 grants; 7 by parallel claims; 9 by §10; the others are unchanged. New cases (section numbers as above):

| # | Case | Actor, authority, record owner | Stop or evidence |
|---|---|---|---|
| W1 | Validation pilot before activation | Orchestrator under the pilot's own authorization; its validation record (§2) | Pilot bounds; success activates nothing |
| W2 | Valid execution path while B2 applies | §2 condition 1 fails; task stays Direct | No dispatch |
| W3 | Transfer under a transfer grant | Orchestrator directs (§3); outgoing writer records Writer and stops; incoming verifies (collab §1) | Commit needs its own authorization |
| W4 | Dispatch grant without transfer grant | Orchestrator dispatches read-only work or to the current writer; Writer unchanged (§3) | A needed transfer is escalated or batched |
| W5 | Authorization withdrawn, orchestrator not the writer | Operations stop at once; effective writer records Direct (§2) | None available: pending, reported; stale Mode line grants nothing |
| W6 | Suspension while a worker runs | Orchestrator contains it (§8 step 2) | Treated as active until stop confirmed; reconcile before resuming |
| W7 | Orchestrator lost right after dispatch | In-flight fields already in records (§10); Direct fallback (§8) | Stale claim confirmed by the Project Owner (collab §9 step 5) |
| W8 | Two disjoint branch writers, shared records | Main-checkout writer records claims and serializes shared records (collab §4) | Integration order; budget is the task total; else sequential |
| W9 | Outgoing writer unavailable, stale ownership | Incoming writer does not self-grant; records only as the Project Owner directs (collab §1) | Project Owner confirmation |
| W10 | Move to In Review | Authorized effective writer, after findings are resolved (`docs/README.md` §2) | Approval stays with the Project Owner (§3) |

Executed before the correction commit: `git diff --check` exit 0; before this paragraph, round `fb612f2..` +57/-23 (4 paths) and cumulative `5652190..` +242/-31 (273 changed lines, limit 300; earlier phases were also kept within 300 cumulatively); longest file `docs/README.md`, 228 lines; 13 relative links, 0 broken; both shared skills parse with PyYAML and their `.claude/skills/` links resolve; privacy grep on added lines, no match. Documents stay Draft. Not run: application tests, runtime pilots, independent re-review.

## Next
- Codex re-reviews per the Reviewer line and Review base in `status.md`, when the Project Owner relays the assignment. Out of scope: approval, push, PR, merge, delegation, runtime pilots (Phases 6 to 8).
