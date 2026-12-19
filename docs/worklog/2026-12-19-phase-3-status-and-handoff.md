# Worklog: Phase 3 status and handoff refactor

| Field | Value |
|---|---|
| Class | Living (see `docs/README.md` §2) |
| Date | 2026-12-19 (Asia/Ho_Chi_Minh) |
| Contributors | Claude Code (Draft writer, retrospective author); Codex (independent Reviewer); Hermes (Planner, verifier); Project Owner (approver) |
| Outcome | Completed (approved by the Project Owner at `49d610b`; squash-merged as `a089b6a`, PR #5) |
| Related | [Review record](../07-progress/handoffs/2026-12-18-status-and-handoff-review.md), [Draft handoff](../07-progress/handoffs/2026-12-18-status-and-handoff.md), [agent-collaboration.md](../06-engineering/agent-collaboration.md), [status.md](../07-progress/status.md) |

## Objective and problem
Make `status.md` a concise snapshot and make handoffs reliable for tool switches, unfinished sessions and recovery without chat history. Before the change (`2cda222`), `agent-collaboration.md` passed ownership to the reviewer on every pass-on ("sets the Owner line ... to the reviewer"), the `handoff` skill set Owner to the recipient on every handoff, and recovery was one line: check `git status` and the Owner line, stop on unexplained changes. The Draft (`dd94a18`) added a recovery sequence but stopped on any mismatch with `status.md` or the handoff before checking for a squash merge. Round 1 found six Important gaps: some inherited, such as the skill's Owner rewrite (I2, unchanged from `2cda222`), and some introduced by the Draft, such as that order (I4).

## Work performed
Four rounds on `docs/status-and-handoff`: Draft `dd94a18`, corrections `8740cd6`, `e04a33e`, `bd1d452`, then the records `49d610b` and `705c8d3`. Nine files changed in the integration (+225/-67). The rules now separate five things: status (snapshot), operational handoff (transfer or interruption), review record (findings and resolutions), the recovery check (§9), and the effective writer.

## Decisions and reasoning
- **Task Owner vs effective writer:** Owner is the responsible agent and moves only on reassignment; an optional Writer line overrides who writes; effective writer = Writer if present, otherwise Owner. Reason: three roles (responsible, writing, reviewing) had been collapsed into one Owner line, so reviewing implied owning. Owner: `agent-collaboration.md` §1.
- **Distinct records:** `status.md` is the resume point; a handoff exists only for a transfer of writing or an unfinished session; a rule-document review always gets one review record per unit, closed at the Project Owner's decision. Reason: commit bodies are lost on squash merge and chat is not durable. Owner: `agent-collaboration.md` §8, `docs/README.md` §2.
- **Recovery without chat:** a fixed command set, records classified before mismatches are judged, squash merges recognised by PR number and content comparison, untracked files listed with `--untracked-files=all`. Order matters: while records still reference a branch that was squash-merged, that branch no longer matches `develop`, so stopping on the mismatch before classifying the records can wrongly block recovery. Owner: `agent-collaboration.md` §9.

## Alternatives and trade-offs
- Less paperwork: read-only review alone gets no handoff, only `status.md`. The cost surfaced in Round 2 (N2): the exclusion could suppress the review record for a rule-document review, so the rule now makes that record unconditional.
- One open review record per unit, appended per round, instead of one file per round. The Draft marked this `[Assumption]`; Round 1 I3 forced the open/closed definitions that make it consistent with "closed files are never edited".
- Other alternatives: none recorded.

## Verification
- Reviewer outcome, from the review record: Round 1 NOT READY (Important 6, Minor 2); Round 2 NOT READY (4, 2); Round 3 NOT READY (1, 3); Round 4 READY (0 findings). Critical 0 throughout.
- Executed retrospectively by Claude Code on 2026-12-19, not by the original writer or reviewer: `git diff --shortstat 2cda222 a089b6a` = 9 files, +225/-67; `git diff --check 2cda222 a089b6a` exit 0; commits `bd1d452`, `49d610b`, `705c8d3` exist; PyYAML parses the `handoff` skill frontmatter; `.claude/skills/handoff` resolves to the shared skill; relative links in the changed documents resolve, except two template placeholders that point from copies, not from `_templates/`.
- Walkthrough only: the ownership and recovery scenarios; the review record states the same limit.
- Limits: no runtime transfer or interruption pilot, no runtime skill discovery test, no documentation verification command, no application tests. The original writer's completion report was relayed through chat; its raw command outputs were not preserved as tracked evidence and were not recovered ([review record](../07-progress/handoffs/2026-12-18-status-and-handoff-review.md), Verification).

## Outcome and lessons
The rules were integrated and are Approved. Lessons the record supports: (1) state a rule once and have other documents cite it; Round 3 R1 found the same Owner rule contradicted in several places until `agent-collaboration.md` §1 became canonical. (2) Evidence that exists only in chat cannot be re-verified (Round 1 I6, Round 2 M2). (3) A parser caught what reading missed: an unquoted colon broke the skill's YAML frontmatter (Round 3).

## Follow-up
The ownership rules have only been walked through, never exercised in a live transfer; the Project Owner's F1-F8 decision remains pending in [status.md](../07-progress/status.md).
