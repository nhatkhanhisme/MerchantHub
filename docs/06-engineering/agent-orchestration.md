# Agent Orchestration

| Field | Value |
|---|---|
| Status | Draft |
| Owner | Project Owner |
| Gate | Full rule document (`docs/README.md` §§2, 5) |
| Updated | 2026-12-20 |

How an orchestrator coordinates agents in Orchestrated Mode. Direct Mode needs nothing from this file: `AGENTS.md` and `agent-collaboration.md` are its complete workflow. This file owns only orchestration-specific rules and cites the rest.

## 1. Modes
- **Direct Mode (default):** the Project Owner assigns agents and relays their work (`agent-collaboration.md` §3). No orchestrator, Task Brief or Worker Result is required.
- **Orchestrated Mode:** an orchestrator turns a Project Owner request into Task Briefs for workers, verifies their results and reports back. It applies to a task only while §2 holds; otherwise the task runs in Direct Mode.
- **Preferred future distribution** `[Decided]`: Hermes orchestrates, reviews independently and reports; Claude Code plans and designs; Codex implements and tests; the Project Owner decides, approves and oversees. Roles stay per task and interchangeable (`agent-collaboration.md` §2). This distribution is inactive until §2 holds.

## 2. Activation and deactivation
Orchestrated Mode is active for a task only while all of these hold:
1. This file is Approved.
2. The Project Owner explicitly authorizes it for that task or a named set of tasks, naming the orchestrator and whether it may dispatch read-only workers, writing workers or both.
3. Each execution path it will use (orchestrator to worker, per tool and action) is Observed (§9).
4. `status.md` records the mode, the orchestrator and the authorization's scope (Mode line, `docs/_templates/status.md`).

An Approved protocol, an available tool or a past authorization activates nothing by itself.
- **Suspend:** stop dispatching on an immediate escalation (§6), a failure §8 cannot reconcile, or a Project Owner instruction. Resume once the cause is resolved within remaining authorization.
- **Cancel:** the Project Owner cancels a task or a worker run; the orchestrator applies §8.
- **Deactivate:** when the authorization ends or is withdrawn, or a condition above stops holding. The orchestrator stops dispatching, applies §8 to running workers and records Direct in `status.md`. Deactivation moves no Owner or Writer and skips no review.

## 3. Authority
Effective authority is the intersection of the Approved repository rules, the Project Owner's explicit authorization, the assigned task scope and the permissions the runtime enforces. No layer expands another.
- A Task Brief conveys authority; it never creates it. A brief may narrow authority, never widen it.
- Only the orchestrator dispatches, within its authorization. Workers never redelegate.
- The orchestrator is not, by that role, the Task Owner, effective writer or reviewer; it holds those only when assigned (`agent-collaboration.md` §1).
- Within authorization, routine work needs no new approval: reading, investigation, verification, in-scope corrections including Minor fixes, and re-dispatch after a reconciled failure.
- Reserved to the Project Owner, as in `AGENTS.md` §4: gate moves and approvals, commits beyond the authorization, push, PRs and other GitHub writes, merge, deploy, deletion, dependencies, permissions and trust, human-review areas, scope expansion and product decisions.

## 4. Orchestrator responsibilities
1. Analyze the request; load context (`AGENTS.md` §2); run the recovery check (`agent-collaboration.md` §9).
2. Fix scope, routing (`docs/README.md` §8) and the actions that still need authorization.
3. Decompose into one-concern tasks ordered by dependency. Reuse plan tasks and IDs; keep no second registry.
4. Assign agent, role and effective writer per task, and issue a Task Brief (§5).
5. Track workers; enforce timeouts and stop conditions.
6. Verify each Worker Result independently (§9) before relying on it.
7. Arrange independent review and route corrections (§7).
8. Keep the existing records current (§10).
9. Report outcomes to the Project Owner with open decisions batched (§6).

## 5. Contracts
Both are plain Markdown in the dispatch or reply. Omit fields that do not apply. A brief missing a needed field means stop and ask. Neither is persisted on its own: content that must survive a session goes into the record that already owns it (plan, `status.md`, handoff or review record).

**Task Brief**
```markdown
- Task: <objective and expected outcome; plan task, issue or record>
- Context: <required reading, prerequisites, dependencies>
- Assignment: <agent, role, effective writer>
- Authority: <authorization source; permitted actions>
- Paths: <allowed paths; exclusions; change budget>
- Git: <branch, worktree, pinned baseline commit>
- Done when: <acceptance criteria; verification required>
- Evidence: <what to return>
- Limits: <timeout; stop conditions; escalation boundaries>
```

**Worker Result**
```markdown
- Task: <reference>; <agent and role>; outcome: Completed / Partial / Blocked / Failed
- Git: <baseline found; resulting HEAD; affected paths>
- Work: <what was done; links to decisions>
- Verification: <commands, results, evidence location>
- Gaps: <failures, [Assumption]s, unverified claims>
- Remaining: <work left; decisions required>
- Tree: <clean or uncommitted paths; writing kept, paused or returned>
```

## 6. Escalation
- **Immediately:** security or secret exposure, a tenant-isolation risk, a destructive action, an ownership conflict, an unexplained repository mismatch, or a worker acting outside its brief.
- **Batched:** ordinary open decisions, grouped in one message with options and a recommendation while independent work continues.
- A worker that needs an out-of-scope action does not take it; it returns the need under Remaining. The orchestrator proceeds only if existing authorization already covers it; otherwise it escalates.
- Approval comes only from the Project Owner. The orchestrator may relay a decision with its source; it never infers, extends or grants one. A gate moves only as `docs/README.md` §2 records it.

## 7. Ownership, review and correction
- Ownership and writing transfers follow `agent-collaboration.md` §§1, 8. Read-only review transfers nothing.
- An agent never reviews work it wrote or directed in substance. The orchestrator may review an artifact only if it was neither its author nor its writer; otherwise it assigns another reviewer.
- Findings and resolutions follow `AGENTS.md` §7 and `agent-collaboration.md` §6. The orchestrator routes findings to the effective writer; Minor fixes proceed under the existing authorization; Critical findings and `Blocked: Project Owner` gaps escalate.

## 8. Execution, failure and recovery
- **Sequential by default.** Parallel work follows `agent-collaboration.md` §4 and also needs every parallel execution path Observed (§9). Overlapping paths are never dispatched in parallel.
- **On timeout, cancellation, failure or interruption:**
  1. Suspend dependent work.
  2. Establish whether the worker has stopped. Until confirmed, treat it as active and dispatch no writer to its paths.
  3. Preserve all changes; never reset, stash, clean or overwrite them.
  4. Reconcile Git state, ownership and evidence with `agent-collaboration.md` §9.
  5. Resume only within remaining authorization; never retry blindly.
  6. Escalate ownership or safety problems that stay unresolved.
- **Recovery without chat:** Git and the existing records carry everything needed to resume (`agent-collaboration.md` §9).
- **Fallback:** if the orchestrator or a worker is unavailable, the task continues in Direct Mode under the same records. Fallback moves no Owner or Writer and skips no review. Missing optional tools or skills use the manual fallbacks in `AGENTS.md` §7.

## 9. Capability and evidence
Classify each capability for a stated scope (tool, mode, action):
- **Observed:** seen working in this environment, with recorded evidence.
- **Documented:** described by official documentation, not yet observed.
- **Unverified:** claimed or inferred without evidence.
- **Unavailable:** absent within the stated scope.

Capability evidence and versions live in the record of the validation that observed them, never in this file. Tool availability is not authorization. A successful worker response is not verified work. An orchestrator's internal child agents are not external CLI workers; each is a separate execution path. Before reporting completion, the orchestrator inspects or re-runs evidence suited to the acceptance criteria (Git state, diffs, test output) and states what it could not verify (`AGENTS.md` §4).

## 10. Records
- `status.md`: mode, orchestrator and authorization scope for the active task; no per-worker history.
- Handoffs and review records: `agent-collaboration.md` §8. Moving writing between workers is a transfer of writing.
- Worklogs: one per meaningful outcome (`agent-collaboration.md` §10), never per worker run.
