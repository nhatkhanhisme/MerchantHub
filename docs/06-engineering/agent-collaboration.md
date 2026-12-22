# Agent Collaboration

| Field | Value |
|---|---|
| Status | Approved |
| Owner | Project Owner |
| Approved | 2026-12-22 (Phase 5 orchestration protocol), 2026-12-20 (Phase 4 worklogs), 2026-12-18 (Phase 3 status and handoff), 2026-12-18 (Phase 2 portable rules), 2026-12-17 (Phase 1 privacy revision) |
| Updated | 2026-12-20 |

How agents share work on MerchantHub. This file is the complete Direct Mode protocol; Orchestrated Mode adds only `agent-orchestration.md`. `AGENTS.md` §8 is the summary; this file owns the protocol. Document rules stay in `docs/README.md`.

## 1. Principles
- **The Project Owner coordinates assignments,** or in Orchestrated Mode an authorized orchestrator (`agent-orchestration.md`). Workers never call, message, wait on or redelegate to each other. Work moves between them only through git-tracked files that the Project Owner, or an authorized orchestrator, points the next agent to.
- **Roles belong to tasks, not tools.** Either agent can take any role.
- **One writer per branch.** Exactly one agent session writes to a branch at a time. Writing changes hands only when the Project Owner's assignment, or an orchestrator's transfer grant (`agent-orchestration.md` §3), says so, by setting Writer (below) or, on a claimed branch, by changing its parallel claim (§4).
- **Three separate things.** The *Task Owner* (`status.md` Owner line) is responsible for the task and changes only when the Project Owner reassigns that responsibility; a worker assignment inside an existing task never changes it. The optional *Writer* line is an explicit writing override. **Effective writer = Writer if present, otherwise Owner; with neither, nobody writes.** On a branch under a parallel claim (§4), the effective writer is the claim's writer, for its paths only and only while the claim verifies; a missing, retired, revoked or unverifiable claim leaves nobody writing in that scope and never falls back to Writer or Owner. A read-only assignment grants no writing, even to the effective writer. Only the effective writer writes, within the existing authorization; commit authorization stays explicit. An ordinary writing transfer sets Writer, not Owner; returning ordinary writing to the Owner removes Writer. A transfer on a claimed branch changes only that claim (§4), even when it passes to the Owner; Owner and Writer stay unchanged. A *reviewer* reads a pinned range independently, does not commit, starts from the Reviewer line and Review base in `status.md`, and changes neither Owner nor Writer. During review the effective writer pauses on the reviewed range and resumes authorized corrections when the verdict arrives, with no new assignment per round.
- **Transfer sequence.** The authorized outgoing writer records the transfer (Writer line, and a handoff per §8) in its commit, then stops. The incoming writer verifies the assignment, the recorded Owner and Writer, and the repository state (§9) before writing. No agent grants itself writing; if the outgoing writer cannot record the transfer, the incoming writer records it only as the Project Owner's assignment directs (§9 step 5). On a claimed branch, the parallel transfer in §4 replaces this sequence. Resuming as the same effective writer after an interruption is not a transfer.
- **Files over chat.** Anything the next agent needs is in `status.md`, a handoff (when one is written), the plan or a document's Review section. Chat history does not carry over.

## 2. Roles
| Role | Does | Writes | Never |
|---|---|---|---|
| Planner | Spec, plan, ADR drafts with the workflow skills (`AGENTS.md` §7) | Docs on its own branch | Application code |
| Implementer | Assigned documentation or application tasks, following `AGENTS.md` §§4, 7 and routing in `docs/README.md` §8 | In-scope docs, code, tests and evidence | Expand the authorized scope |
| Reviewer | Independent review of a pinned, committed range | No commits; reports findings or enters them in an authorized Review section for the writer to commit (§6) | Edit code or fix findings |
| Tester | Runs and extends tests against the ACs | Tests and evidence | Change production code to make a test pass |

One agent may hold several roles in sequence. Implementer and Reviewer of the same unit are always different sessions, preferably different tools.

## 3. Lifecycle
| Step | Who | Artifact |
|---|---|---|
| 1. Assign | The Project Owner assigns the task, the role and the agent; in Orchestrated Mode, an orchestrator within its grants | Prompt or Task Brief to the agent |
| 2. Claim | The assignee of a new task named by the Project Owner records itself as Task Owner, and so as effective writer while Writer is absent. A worker assigned inside an existing task changes no Owner and writes only if it is the effective writer under §1; a read-only worker records nothing | `status.md` → Active work |
| 3. Work | The effective writer, following `AGENTS.md` §§4, 7 | Routine checks and in-scope corrections within task authorization; one concern per authorized commit, with a separate "address review" commit per round |
| 4. Pass on | The effective writer commits the unit, records the reviewer and the review base in `status.md`, then pauses writing on that range | `status.md` change in the same commit as the work (claimed branch: §4) |
| 5. Review | Another agent reviews the pinned range read-only, starting from the Reviewer line, using `cross-review` or the manual fallback in `AGENTS.md` §7 | Findings reported per §6, verdict in chat |
| 6. Revise | The effective writer carries the findings into Git per §6, then handles them per `AGENTS.md` §7 | Verified fixes, independent re-review where required, or a recorded push-back |
| 7. Validate | Implementer or Tester: tests, AC check (`docs/README.md` §7) | Evidence in the plan or planless record (`docs/README.md` §8) |
| 8. Complete | The Project Owner approves and squash-merges into `develop` | Status changes per `docs/README.md` §2 |

Steps 4 to 6 repeat until the reviewer's verdict is "ready" or the Project Owner decides. A handoff is written only in the cases in §8; otherwise `status.md` is the record. Any handoff goes in the same commit as the work, except on a claimed branch (§4).

## 4. Avoiding conflicts
- **Default is sequential:** one writer at a time. An assigned reviewer starts from the Reviewer line and Review base in `status.md`, with no handoff. Any other agent waits until it is the effective writer (§1; a transfer of writing follows §8).
- **Parallel work** needs: the Project Owner's go-ahead, one branch and one git worktree per agent (`using-git-worktrees`, under `.worktrees/`), disjoint file areas named in each claim, and an integration order. A worktree isolates files only, not credentials or network.
- **Parallel claims.** The main-checkout writer records each branch claim in `status.md` and commits it before the branch writer starts: writer, branch, worktree, pinned baseline, paths, authorization source, share of the change budget and integration position. A valid claim makes its writer the effective writer for that branch and those paths only; Owner is unchanged, and a claim grants nothing its authorization does not. The assignment names the commit that recorded the claim. Before writing and before each commit, the branch writer verifies the claim at that commit and at the current tip of the main checkout's branch (worktrees share refs: `git show <branch>:docs/07-progress/status.md`, no push needed), never from its own worktree's snapshot, and checks branch, baseline, paths and remaining budget. A claim that is missing, retired, inconsistent with its authorization or unverifiable stops writing; a withdrawal or expiry takes effect at once even while the claim still reads valid. Branch writers never edit shared records; they report through their results, and the main-checkout writer serializes those updates. Branches integrate one at a time in the recorded order; after each, the main-checkout writer reconciles (§9) and retires that claim. `AGENTS.md` §4 limits apply to the task's total across all writers. Without distinct, verifiable claims, isolation or authorization, work sequentially.
- **Shared records on a claimed branch** (the only exception to the same-commit rules in §§3, 8). Wherever a rule has the effective writer record something in `status.md` or a handoff with its work (pass-on, transfer, unfinished session), a branch writer under a claim instead commits only its branch work, if authorized, and hands the facts (§5) and that commit to the main-checkout writer through its result and that commit's message, so they survive without chat; it edits no shared record. The main-checkout writer verifies them and records them in its next authorized commit on its own branch, citing the branch commit. A **parallel transfer** runs in this order: (1) the outgoing writer commits its work and stops; (2) the main-checkout writer verifies the work commit, the evidence, the branch scope, the current grant and that the outgoing writer has stopped, then in one coordination commit writes the handoff, or appends to an open review record (§8), and changes the claim to the incoming writer, with Owner and the Writer line unchanged; (3) the incoming writer verifies the assignment, the work commit and branch state, the coordination commit (named in its assignment as the claim commit) and the claim at the current tip, its paths, budget and stop conditions, and only then writes. Until step 2 is committed and verifies, the transfer is incomplete: no writer starts, the work is preserved, nothing falls back to Writer or Owner, and the main-checkout writer reconciles under §9, or the Project Owner if that writer lacks authority. Handoff and claim then follow separate events. The main-checkout writer closes the handoff (§8) in a later commit once a verified result shows its next step done; closing changes no claim and grants or extends no authority. The claim stays valid while its authorization and the conditions above hold: only a later parallel transfer changes it, integration and reconciliation retire it (above), and a withdrawal or expiry stops writing at once, whatever the records show.
- **Never parallel:** registries (`docs/README.md` §6), `status.md` (only the agent working in the main checkout edits it), the same plan, or the same migration folder.
- **Before writing,** run the recovery check in §9.
- **Never** reset, stash, rebase or overwrite another agent's changes.

## 5. Handoff content
When a handoff or review record is written (§8), use the `handoff` skill if available or fill `docs/_templates/handoff.md` manually. A handoff must give: objective, scope, from/to agent and the role requested, technical decisions (links to their owning documents), files changed, verification run and results, open problems, and the next step with its stop point. A claim that was not verified is marked `[Assumption]`.

## 6. Review records
Findings go as rows in the Review table (`| Reviewer | Finding | Resolution |`) of the document that owns the work (the plan for code; the spec, PRD, SRS, plan or ADR for docs). For bounded work without a plan, use the tracked record in `docs/README.md` §8 for findings, resolutions and verification evidence. A plan review that covers ADRs puts each finding in the Review table of the document it concerns; the plan links its ADRs. Rule documents (`docs/README.md`, `AGENTS.md`, `CLAUDE.md`, this file) have no Review section: they are reviewed in chat at the Project Owner's request, and the record follows `docs/README.md` §2: one review record per unit (§8). Reviewers do not commit: a reviewer reports findings, or enters them without committing in a Review section that the assignment explicitly authorizes; without that authorization it edits nothing. The writer commits entered findings unchanged, attributed to the reviewer. Reviewer: `<tool> (<role>, <skill or manual>), <date>`. Finding: severity (`Critical`, `Important`, `Minor`, or `Blocked: Project Owner` for a gap only the Project Owner can close), location (`path:line`), the problem and a suggested fix. The implementer fills Resolution.

## 7. What lives where
| Information | Lives in | Tracked |
|---|---|---|
| Rules, conventions, decisions | `AGENTS.md`, `docs/`, ADRs | Yes |
| Current snapshot and owner | `docs/07-progress/status.md` | Yes |
| Session narrative | `docs/07-progress/handoffs/` | Yes |
| Meaningful outcomes, reasoning, lessons | `docs/worklog/` (§10) | Yes |
| Review findings | The owning document's Review section, or planless record (`docs/README.md` §8) | Yes |
| Worktrees, tool sessions, caches, personal settings | `.worktrees/`, `~/.claude`, `~/.codex`, `*.local.*` | No |

A closed handoff is history and is never edited again (§8). Decisions found in a handoff move to their owning document.

## 8. Handoffs and review records
Write one only in the cases below; otherwise `status.md` is the record.
- **Operational handoff:** a new dated file (suffix `-2` if the name exists) for a transfer of writing or an unfinished session. It closes in the commit that completes its next step, which sets State to Closed and removes the `status.md` link; on a claimed branch, in the main-checkout writer's later commit (§4). Closing changes no writing authority.
- **Review record:** one file per reviewable unit under rule-document review (§6). It opens with the Draft commit and closes in the commit that records the Project Owner's decision, which sets State to Closed. While open, the writer appends one labelled section per round (reviewer, date, range, verdict, findings, resolutions, evidence) and removes nothing; completing the next step of a transfer or unfinished session appended there does not close the record. A closed file is never edited.

| Situation | Record |
|---|---|
| Tool switch where the recipient takes over writing, or a session ends unfinished | New operational handoff |
| The same, inside an open review record | Append to that record; no new file |
| Read-only review alone, either tool | None: `status.md` Reviewer and Review base; findings per §6 |
| Rule-document review, either tool, read-only or not | Review record, always. A transfer or unfinished session during it is appended there |

A handoff and its `status.md` change go in the work's commit, except on a claimed branch (§4). The assignment's commit authorization covers them; push and GitHub writes need their own approval (`AGENTS.md` §4). A transferring writer stops after that commit; an effective writer awaiting review pauses (§1). The Project Owner, or an orchestrator relaying the assignment, says "Continue from the latest handoff"; the next agent loads context per `AGENTS.md` §2, runs §9, and writes only if it is the effective writer under §1, re-verifying any parallel claim per §4. Owner changes only if the Project Owner reassigns the task.

## 9. Recovery check
Run it in every session that did not create the current branch state.
1. Collect: `git branch --show-current`, `git rev-parse HEAD`, `git status --short --untracked-files=all` (lists untracked files, not collapsed directories), `git diff --cached --stat`, `git diff --stat`, `git log --oneline -5`.
2. Classify the records first. A handoff is valid only while its branch and base match; `status.md` wins on conflict. If the recorded branch was squash-merged, its commits are not on `develop`: confirm by PR number or `git log develop`, compare content with `git diff <branch-tip> develop -- <paths>`, take the new `develop` commit as base and do not resume the merged branch.
3. A mismatch that step 2 does not explain: stop and ask.
4. Uncommitted work is known only if the assignment, `status.md` or the handoff names its paths. Preserve it, staged, unstaged and untracked alike; never reset, stash, clean or overwrite it. Inspect read-only: `git diff --cached` and `git diff` for tracked changes; for a known untracked path, read the file itself or use `git diff --no-index /dev/null <path>`. Never stage to inspect. Never open `.env` files, credentials or ignored local data (`AGENTS.md` §4); name the path only. Any other path: stop and ask.
5. No handoff after an interruption: the effective writer under §1 holds the claim; on a branch under a parallel claim, that is the claim's writer, revalidated per §4 against the claim commit and the current main-checkout branch tip, still without shared-record edits. Rebuild from `git log` and the diffs, mark gaps `[Assumption]`, and have the Project Owner confirm a stale claim before taking over.

## 10. Worklogs
A worklog report explains one meaningful outcome so the Project Owner can understand, explain, learn from and present it. It summarizes and links the authoritative source (status, handoff or review record, ADR, plan or spec, git); it replaces none of them, records no approval and adds no gate.
- **Create** one report per meaningful outcome, which may span commits, sessions and contributors: a completed feature or significant improvement, a nontrivial bug investigation and resolution, a meaningful refactor or infrastructure milestone, a technical experiment with useful conclusions. A Partial, Blocked or Failed outcome qualifies when it gives substantive learning or evidence.
- **Do not create** one for a conversation, session or commit; a routine review or correction round; a typo or formatting change; a routine test rerun; a handoff without a new outcome; a read-only inquiry without a meaningful outcome.
- **Write** from `docs/_templates/worklog.md` at `docs/worklog/YYYY-MM-DD-<topic>.md`: the date in Asia/Ho_Chi_Minh (a reporting convention, not an application timezone decision), a lowercase English kebab-case topic. If the name exists, add the first unused suffix: `-2`, then `-3`, and so on; never overwrite a report. Contributors by tool and role (`AGENTS.md` §10). State only what evidence supports; never invent alternatives, motivations, lessons, measurements or results. Completed is not Approved.
- **Index:** `docs/worklog/INDEX.md` keeps exactly one row per report (date, topic linked to the report, outcome), newest first, matching the report's metadata. A new report and its row go in the same commit. Whenever a report changes, check its row; if the date, title, outcome or filename changed, update the row in that commit; a body-only correction needs no row edit. The effective writer (§1) does both; index writes are serialized like `status.md` (§4). The first report creates the index; no empty placeholders.
- Reports are Living: correct one in a later commit. No skill, hook or tool is required.
