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

### Round 1 supplement
Added in Round 2 at the reviewer's request (R2-03): each Round 1 finding's consequence and suggested correction, summarized from Codex's review of `5652190..fb612f2` (not verbatim), supplementing the rows above. Locations as in those rows.
- R1-01: missing B2 conditions and pilot/operation separation could allow premature delegation; distinguish the B1/B2 boundary, protocol approval, separate pilot authorization and later operational authorization.
- R1-02: the conflict with `agent-collaboration.md:15` can stall transfers on repeated human assignments or treat dispatch as an implicit transfer; allow explicitly bounded orchestrator-directed transfers, keeping recorded Writer transitions and separate commit authorization.
- R1-03: withdrawal or an unavailable writer can prevent a safe status update; define the requesting and recording actors and the pending state under existing ownership and recovery rules.
- R1-04: an out-of-scope worker can keep producing effects; define stopping or active-worker treatment and require reconciliation before resuming.
- R1-05: assignment, baseline, authority, paths and stop conditions are unrecoverable if the orchestrator disappears before a result or handoff; require minimum recoverable information in existing owning records before dispatch, without a duplicate registry.
- R1-06: distinct writing claims, shared-record serialization and shared budgets are undefined, so disjoint workers cannot reconstruct their authority; define branch claims, serialized integration and aggregate accounting, and prevent worker sessions from evading limits.
- R1-07: reserving all gate moves can block authorized preparation of In Review and add needless human intervention; reserve only the decisions and terminal transitions the approved lifecycle assigns to the Project Owner.

## Round 2
Codex (Reviewer, cross-review using the Approved procedure at `5652190`), 2026-12-20, primary range `fb612f2..818940c`, cumulative `5652190..818940c`. Original verdict: **NOT READY** (open: Critical 0, Important 6, Minor 1, Blocked 0). Resolved: R1-01, R1-02, R1-07. Partially resolved, still Important: R1-03, R1-04, R1-05, R1-06. New: R2-01 Important, R2-02 Important, R2-03 Minor. Hermes (Planner) verified the findings. Locations refer to `818940c`. Resolutions are the writer's claim, pending re-review. Size exception: this session also wrote the Draft and Round 1; the Project Owner explicitly allowed it to exceed the `AGENTS.md` §4 per-session limit for Round 2 only (2026-12-20). Nothing follows from it for later rounds.

| Reviewer | Finding | Resolution |
|---|---|---|
| Codex (Reviewer, cross-review), 2026-12-20 | R1-03 Important (partial), `agent-orchestration.md:27-28`: an available writer whose writing or commit authority was withdrawn is not handled, so the Mode line can stay stale with no pending state or reporting duty, and a writer might infer permission after expiry. Treat an unavailable writer and missing writing or commit authority as pending reconciliation, report it, act only when authorized. | Claude Code (Draft writer): §2 Deactivate makes withdrawal effective at once, regardless of any record. "Recording a change": coordinating grants no right to edit records; the writer records only while holding writing and commit authority; otherwise the update is pending reconciliation, reported to the Project Owner at once and recorded only when authorized; status sync waits; no self-takeover. |
| Codex (Reviewer, cross-review), 2026-12-20 | R1-04 Important (partial), `agent-orchestration.md:25, 90, 92`: suspension names containment, but §8 only asks whether the worker stopped, so an out-of-scope worker may keep producing effects while observed. Require an actual authorized stop, cancel or isolation action and verify it; otherwise treat the worker as active, suspend, block conflicting reassignment and integration, escalate. | Claude Code (Draft writer): §8 step 2 now takes an authorized stop, cancel or isolation action that the execution path supports and verifies it; if unavailable, unauthorized, unsuccessful or unconfirmed, the worker is active, affected and dependent operations stay suspended, nothing conflicting is assigned or integrated, and it escalates at once. No backend is assumed to support cancellation; permissions are never expanded to contain. |
| Codex (Reviewer, cross-review), 2026-12-20 | R1-05 Important (partial), `agent-orchestration.md:111`: recovery facts are required only for writing dispatches and need not stay accessible once the orchestrator disappears. Require minimum recoverable facts before any dispatch in accessible tracked records; no write permission for read-only workers; no dispatch otherwise; records never replace authorization. | Claude Code (Draft writer): §10 now covers read-only and writing dispatches, adds scope and pending-result state, requires access without chat or the originating session, reuses existing entries with no new record, brief copy or commit, keeps read-only workers read-only, forbids dispatch when facts cannot be established, and states that records show what was granted, not that it still holds. |
| Codex (Reviewer, cross-review), 2026-12-20 | R1-06 Important (partial), `agent-collaboration.md:16, 47`: claims live in the main checkout while effective writing stays one Owner/Writer line, and a worktree may hold an older status snapshot, so a branch writer cannot establish its entitlement. Define the authoritative claim, its relation to the effective-writer rule, verification against a Git reference, retirement and serialization; otherwise no parallel writing. | Claude Code (Draft writer): §1 adds that a valid claim names the effective writer for its branch and paths only. §4 claims are committed by the main-checkout writer, named by commit in the assignment, and verified at that commit and at the main branch's current tip (shared refs, no push) before writing and each commit, never from the worktree snapshot. Invalid or unverifiable claims stop writing; withdrawal wins over a valid-looking claim; each claim retires after its integration; Owner is unchanged. |
| Codex (Reviewer, cross-review), 2026-12-20 | R2-01 Important (new), `agent-orchestration.md:24`: the pilot exception does not keep B2 in force during a pilot, and W1 did not establish that boundary, so a pilot before migration completion could read as authorizing autonomous delegation. Keep pilots subject to B1 and B2; separate non-delegating validation from future delegation; authority B2 withholds needs its own decision. | Claude Code (Draft writer): §2 adds that pilots stay subject to every decision in force, including B1 and B2; a pilot validates execution paths under the existing role model and never enables operational orchestration, expands permissions or authorizes autonomous delegation; authority B2 withholds waits for a separate explicit Project Owner decision. W1 is reassessed below; its Round 1 row is unchanged. |
| Codex (Reviewer, cross-review), 2026-12-20 | R2-02 Important (new), `agent-collaboration.md:33-34`: the Claim step lets any assigned agent record itself as Task Owner, so a delegated worker could overwrite Owner or infer writing authority. Separate initial ownership assigned by the Project Owner from worker assignments; trace through rules, template and skills; keep no unconditional relay requirement. | Claude Code (Draft writer): the Claim step limits Owner self-recording to a new task's assignee named by the Project Owner; workers inside a task change no Owner and write only as the recorded Writer or under a claim; read-only workers record nothing. Traced: `AGENTS.md` §8 (role assignment), `agent-collaboration.md` §1 (relay; Owner changes only by the Project Owner) and §8, `agent-orchestration.md` §3, the status template Writer line, `cross-review`. The `handoff` skill, outside this revision's files, changes Owner only on reassignment, which §1 now reserves to the Project Owner: no conflict. |
| Codex (Reviewer, cross-review), 2026-12-20 | R2-03 Minor (new), this record, line 60: the Round 1 rows omit the reviewer's consequences and suggested corrections, and Round 1 replaced the Draft's Next instruction, against the append-only rule. | Claude Code (Draft writer): Round 1 supplement added above (summary, not verbatim); the Draft's Next instruction restored under Next as labelled history, the newer one kept; this section inserted before Next. This correction deletes no line of the record (`git diff` shows additions only). |

Codex's scenario assessment at `818940c`: original 1-5 conditional pass (pilot boundary, R2-01); 6 insufficient (R2-02); 7 passes for overlap but not for disjoint branch claims (R1-06); 8 insufficient containment (R1-04); 9 insufficient dispatch recovery (R1-05); 10-12 conditional pass (withdrawal, R1-03). W1 insufficient under B2 (R2-01); W2 pass; W3-W4 conditional (worker claim, R2-02); W5-W6 insufficient (R1-03, R1-04); W7-W8 insufficient (R1-05, R1-06); W9-W10 pass. Combined cases: withdrawal with an active worker needs containment and pending-record handling; orchestrator loss before results needs recovery facts independent of chat; a reviewer who corrected or substantively directed work is ineligible to review it; authorization cannot be inferred from a Mode line or Task Brief. The stale-claim confirmation stays inherited and in force.

Round 2 correction (Claude Code, 2026-12-20, start HEAD `818940c`, clean tree). Walkthrough by reading, not runtime; one counterexample per open finding and combined case:

| Case | Counterexample | Outcome under the corrected rules |
|---|---|---|
| R1-03 | Authorization withdrawn; the writer is available but its commit authorization has expired | Operations stop at once; the update is pending and reported; nothing is recorded until authorized; the stale Mode line grants nothing |
| R1-04 | An out-of-scope worker keeps running and its backend offers no cancel | Treated as active; affected and dependent work suspended; nothing conflicting assigned or integrated; immediate escalation |
| R1-05 | Orchestrator lost right after a read-only dispatch | Records name worker, scope, baseline and pending result; a replacement session reconciles; a grant in doubt is confirmed with the Project Owner |
| R1-06 | The branch worktree's `status.md` predates its claim | The writer reads the claim at the recorded commit and the main branch tip, not its snapshot; a missing or retired claim stops writing |
| R2-01 | A pilot before migration completion asks Hermes to dispatch workers autonomously | B2 still applies; the pilot cannot authorize it; it waits for a separate Project Owner decision |
| R2-02 | The orchestrator dispatches Codex inside an existing task | Owner unchanged; Codex writes only as the recorded Writer under a transfer grant, or only reads |
| R2-03 | Reconstruct Round 1 without chat | Rows plus supplement give location, problem, consequence and correction |
| Combined | A reviewer who made earlier corrections is asked to review them | Ineligible: it corrected the work (`agent-orchestration.md` §7, `cross-review`) |

Re-walk of the 12 original scenarios and W1-W10 (writer's claim, pending re-review): 1-5 and 10-12 pass with the pilot boundary and withdrawal rules; 6, W3 and W4 with the Claim step and separate grants; 7 and W8 with verifiable claims; 8 and W6 with active containment; 9 and W7 with §10; W1 passes only for non-delegating validation and stops on any delegation while B2 applies; W5 with pending reconciliation; W2, W9 and W10 unchanged.

Executed before the Round 2 commit: `git diff --check` exit 0; before this paragraph, round `818940c..` +61/-20 (7 paths) and cumulative `5652190..` +288/-34 (322 changed lines; a scope measure, not the session limit); this record has 0 deleted lines against `818940c`, and every line of that version is still present; the restored Draft instruction matches `fb612f2`; longest file `docs/README.md`, 228 lines; 13 relative links, 0 broken; both shared skills parse with PyYAML and their `.claude/skills/` links resolve; privacy grep on added lines, no match. Documents stay Draft; the record stays Open. Not run: application tests, runtime pilots, workers, independent re-review.

## Round 3
Codex (Reviewer, cross-review using the Approved procedure at `5652190`), 2026-12-21, primary range `818940c..185de7b`, cumulative `5652190..185de7b`. Original verdict: **NOT READY** (open: Critical 0, Important 2, Minor 0, Blocked 0); no new findings. Resolved in Round 3: R1-03, R1-04, R1-05, R2-01, R2-03; resolved earlier: R1-01, R1-02, R1-07. Hermes (Planner) verified both remaining findings. Locations refer to `185de7b`. Resolutions are the writer's claim, pending re-review. This correction ran in a new session; the Round 2 size exception does not apply.

| Reviewer | Finding | Resolution |
|---|---|---|
| Codex (Reviewer, cross-review), 2026-12-21 | R1-06 Important (partial), `agent-collaboration.md:47` against lines 82 and 90: a branch writer verifies its claim under §4, but §8 lets a resuming agent write only if the shared Writer or Owner line names it, and §9 step 5 makes that line's writer the claim holder after an interruption without a handoff. An authorized branch writer cannot consistently resume or transfer, and recovery can pick the main task's writer instead of the branch writer. Trace the branch claim through handoff and both recovery paths with the existing definition and §4 verification; revalidate against the claim commit and the current main-checkout tip; no silent fallback to Writer or Owner; no shared-record authority from resuming; separate resuming from transferring. | Claude Code (Draft writer): §1 is now the single effective-writer definition, including the branch-claim case and the rule that an invalid claim leaves nobody writing in its scope, with no fallback. §8 and §9 step 5 refer to it: a resuming agent writes only as the effective writer under §1, re-verifying any claim per §4 against the claim commit and the current main-checkout tip, still without shared-record edits. The transfer sequence adds that the main-checkout writer records a changed claim, the outgoing branch writer only its handoff, and that resuming as the same writer is not a transfer. `AGENTS.md` §8 and §1 "One writer per branch" name a changed claim as the other way writing changes hands. |
| Codex (Reviewer, cross-review), 2026-12-21 | R2-02 Important (partial), `agent-collaboration.md:34` against line 16: the Claim step lets a worker in an existing task write only as the recorded Writer or under a claim, but the Owner writes when Writer is absent, so dispatching the authorized Owner to continue looks prohibited and invites a needless transfer or escalation. Refer the Claim step to the §1 effective writer; keep initial assignment, worker assignment, Owner reassignment, writing transfer and commit authorization distinct; read-only stays read-only; no manufactured Writer. | Claude Code (Draft writer): the Claim step now says a worker in an existing task changes no Owner and writes only if it is the effective writer under §1, which covers the Owner while Writer is absent, the Writer and a claim's writer. §1 adds that a read-only assignment grants no writing, even to the effective writer. No Writer line is needed when writing already belongs to the Owner. |

Codex's scenario assessment at `185de7b`: original 1-5 and 8-12, W1, W2, W5-W7, W9 and W10 satisfy their conditions; W1 stays limited to validation that B1 and B2 permit; W5 and W6 keep active-worker treatment when containment cannot be confirmed. Original 6 and W3-W4 cover ordinary transfers, but the existing effective Owner case remained R2-02. Original 7 and W8 cover overlap prevention and distinct claims, but interrupted branch recovery remained R1-06. Withdrawal, unconfirmed workers, orchestrator loss after read-only dispatch, pilot restrictions and reviewer independence were otherwise covered.

Round 3 correction (Claude Code, 2026-12-21, new session, start HEAD `185de7b`, clean tree, recovery check run). Walkthrough by reading, not runtime; sections are `agent-collaboration.md`:

| # | Case | Actor, claim and authority | Evidence | Stop |
|---|---|---|---|---|
| 1 | Owner A, no Writer | A is the effective writer (§1); continues authorized work with no transfer | `status.md` Owner line | Outside its authorization |
| 2 | Owner A, Writer B | Only B writes (§1); A cannot bypass the override | Writer line | A writes nothing until writing returns |
| 3 | Read-only assignment to A | No writing, even as effective writer (§1) | Assignment | Any write |
| 4 | No Owner, no Writer, no valid claim | Nobody writes (§1) | `status.md` | Ask the Project Owner |
| 5 | Valid claim for B, other main-checkout writer | B writes only on its branch and paths (§§1, 4) | Claim at its commit and the current tip | Out-of-claim path; shared records |
| 6 | Case 5 interrupted, with handoff | B resumes as the same writer, re-verifying the claim (§8); not a transfer | Handoff, claim commit, current tip | Claim fails verification |
| 7 | Case 5 interrupted, no handoff | Claim holder is B, revalidated per §4 (§9 step 5) | Git, diffs, claim | Stale claim: Project Owner confirms |
| 8 | Stale worktree snapshot, valid claim | Use the claim commit and main-checkout tip, never the snapshot (§4) | `git show <branch>:docs/07-progress/status.md` | Unverifiable source |
| 9 | Retired, revoked or unverifiable claim | Nobody writes in that scope; no fallback to Writer or Owner (§1) | Claim state, withdrawal | Stop and report |
| 10 | Proposed takeover of a stale claim | Project Owner confirms first (§9 step 5) | Records | No confirmation |
| 11 | Branch writing changes hands | Main-checkout writer records the changed claim; outgoing writes its handoff and stops; incoming verifies (§1); Owner unchanged | Changed claim commit | No recorded authority |
| 12 | Shared records during recovery | Only the main-checkout writer edits them; a resumed branch writer gains no shared-record edits (§§4, 9) | `status.md` history | Any branch-writer edit |

Consistency: `AGENTS.md` §8, `agent-orchestration.md` §§3, 10, the status template Writer line and `cross-review` agree with §1. Conflict outside scope: the `handoff` skill (step 4) tells the writer of a handoff to set the Writer line in `status.md`; for a branch claim the outgoing branch writer must not edit shared records, and §1 assigns the changed claim to the main-checkout writer. The protocol governs (the skill cites it); a later revision of the skill needs the Project Owner's authorization.

Executed before the Round 3 commit: `git diff --check` exit 0; before this paragraph, round `185de7b..` +41/-12 (4 paths; session limit 300) and cumulative `5652190..` +322/-37 (scope measure); this record has 0 deleted lines against `185de7b`, and all 136 lines of that version are still present; 13 relative links, 0 broken; every `§` reference in `agent-collaboration.md` names an existing section; both shared skills parse with PyYAML and their `.claude/skills/` links resolve; privacy grep on added lines, no match; longest changed rule file `agent-collaboration.md`, 98 lines. Documents stay Draft; the record stays Open. Not run: application tests, runtime pilots, workers, independent re-review.

## Next
- Codex re-reviews per the Reviewer line and Review base in `status.md`, when the Project Owner relays the assignment. Out of scope: approval, push, PR, merge, delegation, runtime pilots (Phases 6 to 8).
- Historical, superseded Draft instruction (`fb612f2`), kept unchanged: Codex reviews the Draft range read-only from the Reviewer line and Review base in `status.md`, when the Project Owner relays the assignment. Out of scope: approval, push, PR, merge, delegation, runtime pilots (Phases 6 to 8).
