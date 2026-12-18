# Agent Collaboration

| Field | Value |
|---|---|
| Status | Draft |
| Owner | Project Owner |
| Approved | 2026-12-18 (Phase 2 portable rules), 2026-12-17 (Phase 1 privacy revision) |
| Updated | 2026-12-18 |

How Claude Code and Codex share work on MerchantHub without an orchestrator. `AGENTS.md` §8 is the summary; this file owns the protocol. Document rules stay in `docs/README.md`.

## 1. Principles
- **The Project Owner coordinates assignments.** Agents never call, message or wait on each other. Work moves between them only through git-tracked files that the Project Owner points the next agent to.
- **Roles belong to tasks, not tools.** Either agent can take any role.
- **One writer per branch.** Exactly one agent session writes to a branch at a time. The writer owns the task until it hands off.
- **Three separate things.** The *Task Owner* is responsible for the task (`status.md` Owner line). The *writer* is the one session that may write to the branch; it is normally the Task Owner. A *reviewer* reads a committed range and changes nothing in it. Where §6 has the reviewer record findings, that is a separate commit the Project Owner assigns; the Owner line names the reviewer as writer until it hands the branch back.
- **Files over chat.** Anything the next agent needs is in `status.md`, a handoff (when one is written), the plan or a document's Review section. Chat history does not carry over.

## 2. Roles
| Role | Does | Writes | Never |
|---|---|---|---|
| Planner | Spec, plan, ADR drafts with the workflow skills (`AGENTS.md` §7) | Docs on its own branch | Application code |
| Implementer | Assigned documentation or application tasks, following `AGENTS.md` §§4, 7 and routing in `docs/README.md` §8 | In-scope docs, code, tests and evidence | Expand the authorized scope |
| Reviewer | Independent review of a finished, handed-off unit | Review section of the affected document or planless record (§6) | Edit code or fix findings |
| Tester | Runs and extends tests against the ACs | Tests and evidence | Change production code to make a test pass |

One agent may hold several roles in sequence. Implementer and Reviewer of the same unit are always different sessions, preferably different tools.

## 3. Lifecycle
| Step | Who | Artifact |
|---|---|---|
| 1. Assign | The Project Owner assigns the task, the role and the agent | Prompt to the agent |
| 2. Claim | The agent records itself as owner | `status.md` → Active work → Owner |
| 3. Work | Owner, following `AGENTS.md` §§4, 7 | Routine checks and in-scope corrections within task authorization; one concern per authorized commit, with a separate "address review" commit per round |
| 4. Pass on | Owner commits the unit, records the reviewer and the review base in `status.md`, then stops writing | `status.md` change in the same commit as the work |
| 5. Review | Another agent reviews the committed range read-only using `cross-review` or the manual fallback in `AGENTS.md` §7 | Findings recorded per §6, verdict in chat |
| 6. Revise | The writer handles findings per `AGENTS.md` §7 | Verified fixes, independent re-review where required, or a recorded push-back |
| 7. Validate | Implementer or Tester: tests, AC check (`docs/README.md` §7) | Evidence in the plan or planless record (`docs/README.md` §8) |
| 8. Complete | The Project Owner approves and squash-merges into `develop` | Status changes per `docs/README.md` §2 |

Steps 4 to 6 repeat until the reviewer's verdict is "ready" or the Project Owner decides. A handoff is written only in the cases in §8; otherwise `status.md` is the record. Any handoff goes in the same commit as the work.

## 4. Avoiding conflicts
- **Default is sequential:** one active agent; the other waits until the Owner line in `status.md` names it (and for a handoff when tools are switched).
- **Parallel work** needs: the Project Owner's go-ahead, one branch and one git worktree per agent (`using-git-worktrees`, under `.worktrees/`), and disjoint file areas named in each claim.
- **Never parallel:** registries (`docs/README.md` §6), `status.md` (only the agent working in the main checkout edits it), the same plan, or the same migration folder.
- **Before writing,** run the recovery check in §9.
- **Never** reset, stash, rebase or overwrite another agent's changes.

## 5. Handoff content
When a handoff is written (switching tools, or a session ending with unfinished work), use the `handoff` skill if available or fill `docs/_templates/handoff.md` manually. A handoff must give: objective, scope, from/to agent and the role requested, technical decisions (links to their owning documents), files changed, verification run and results, open problems, and the next step with its stop point. A claim that was not verified is marked `[Assumption]`.

## 6. Review records
Findings go as rows in the Review table (`| Reviewer | Finding | Resolution |`) of the document that owns the work (the plan for code; the spec, PRD, SRS, plan or ADR for docs). For bounded work without a plan, use the tracked record in `docs/README.md` §8 for findings, resolutions and verification evidence. A plan review that covers ADRs puts each finding in the Review table of the document it concerns; the plan links its ADRs. Rule documents (`docs/README.md`, `AGENTS.md`, `CLAUDE.md`, this file) have no Review section: they are reviewed in chat at the Project Owner's request, and the record follows `docs/README.md` §2: one review-record handoff per unit, which the writer extends each round until the Project Owner decides. A unit that is also transferred uses the same file. Reviewer: `<tool> (<role>, <skill or manual>), <date>`. Finding: severity (`Critical`, `Important`, `Minor`, or `Blocked: Project Owner` for a gap only the Project Owner can close), location (`path:line`), the problem and a suggested fix. The implementer fills Resolution.

## 7. What lives where
| Information | Lives in | Tracked |
|---|---|---|
| Rules, conventions, decisions | `AGENTS.md`, `docs/`, ADRs | Yes |
| Current snapshot and owner | `docs/07-progress/status.md` | Yes |
| Session narrative | `docs/07-progress/handoffs/` | Yes |
| Review findings | The owning document's Review section, or planless record (`docs/README.md` §8) | Yes |
| Worktrees, tool sessions, caches, personal settings | `.worktrees/`, `~/.claude`, `~/.codex`, `*.local.*` | No |

A handoff is history: once its next step is done, it is never edited again. Exception: a review-record handoff stays open until the Project Owner decides on its unit. Decisions found in a handoff move to their owning document.

## 8. Transfers and unfinished sessions
Write a handoff only in these cases; otherwise `status.md` is the record.
| Situation | Handoff |
|---|---|
| The next writer or reviewer uses another tool | Required |
| A session ends with unfinished work | Required; recipient "next session" |
| Review loop within one tool | No: Owner, Reviewer and Review base lines |
| Read-only review | No: verdict in chat, findings per §6 |
| Rule-document review | The review-record handoff (§6) |

Use one open file per unit; do not add a file per round. A handoff and its `status.md` change go in the work's commit and need no approval beyond that commit's authorization; push and GitHub writes still do (`AGENTS.md` §4). After that commit the writer stops. The Project Owner says "Continue from the latest handoff"; the next agent loads context per `AGENTS.md` §2, runs §9, then updates the Owner line.

## 9. Recovery check
Run it in every session that did not create the current branch state.
1. Collect: `git branch --show-current`, `git rev-parse HEAD`, `git status --short` (staged, unstaged and `??` untracked entries), `git log --oneline -5`.
2. Compare with `status.md` (branch, Owner, Review base) and the linked handoff (branch, base). Mismatch: stop and ask.
3. Uncommitted work is known only if the assignment, `status.md` or the handoff names its paths. Preserve known work, staged, unstaged and untracked alike; never reset, stash, clean or overwrite it. Any other path: stop and ask.
4. No handoff after an interruption: the Owner line is the claim. Rebuild from `git log`, `git diff` and `git diff --cached`, mark gaps `[Assumption]`, and have the Project Owner confirm a stale claim before taking over.
5. A handoff is valid only while its branch and base match. `status.md` wins on conflict. After a squash merge the branch commits are not on `develop`: confirm the merge by PR number or `git log develop`, compare content with `git diff <branch-tip> develop -- <paths>`, take the new `develop` commit as base, and do not resume the merged branch.
