# Handoff: Phase 3 review record

| Field | Value |
|---|---|
| Class | Living |
| State | Open |
| Date | 2026-12-18 |
| Branch | `docs/status-and-handoff` from `develop` at `2cda222`, local only |
| From → to | Claude Code (Draft writer) → Codex (Reviewer) |
| Role requested | Reviewer: independent read-only re-review |
| Base / HEAD | `2cda222` / the Round 2 correction commit (parent `8740cd6`) |
| Working tree | Clean at the correction commit |
| Status snapshot | [status.md](../status.md) |

Opened under the Approved rules at `2cda222`: the [Draft handoff](2026-12-18-status-and-handoff.md) is closed and unedited. Its "chat report" verification pointer is replaced by Round 1 below.

## Round 1
Codex (Reviewer, cross-review), 2026-12-18, `2cda222..dd94a18`. Original verdict: **NOT READY** (Critical 0, Important 6, Minor 2, Blocked 0). Hermes (Planner) verified all eight findings. Resolution status below is the writer's claim, pending re-review.

| Reviewer | Finding | Resolution |
|---|---|---|
| Codex (Reviewer, cross-review), 2026-12-18 | I1 Important: Task Owner, writer and reviewer conflated (`agent-collaboration.md`, `AGENTS.md`, status template). | Claude Code (Draft writer): `agent-collaboration.md` §1, §2, §3 steps 4 and 6 and `AGENTS.md` §8 keep the Task Owner stable, make write ownership move only by assignment, and let the writer resume without a status change. Status template Owner line updated. |
| Codex (Reviewer, cross-review), 2026-12-18 | I2 Important: the `handoff` skill sets Owner to the recipient on every handoff. | Claude Code (Draft writer): skill step 4 changes Owner only when writing transfers; frontmatter and intro say so. |
| Codex (Reviewer, cross-review), 2026-12-18 | I3 Important: extending one open handoff conflicts with suffixed files and never-edit. | Claude Code (Draft writer): `agent-collaboration.md` §7 and §8 define operational handoffs (new file, closed when status stops linking them) and review records (one per unit, appended per round, closed at the Project Owner's decision, then immutable); skill steps 2 and Never follow; `docs/README.md` §2, tree and ownership row aligned; template gains a State row. |
| Codex (Reviewer, cross-review), 2026-12-18 | I4 Important: recovery stops on a mismatch before checking for a squash merge. | Claude Code (Draft writer): `agent-collaboration.md` §9 step 2 classifies records and squash integration first; step 3 stops only on an unexplained mismatch. |
| Codex (Reviewer, cross-review), 2026-12-18 | I5 Important: default `git status` collapses untracked directories; inspection of untracked content is unspecified. | Claude Code (Draft writer): §9 uses `--untracked-files=all`, adds read-only inspection of untracked paths, and forbids staging to inspect and opening `.env`, credentials or ignored local data. |
| Codex (Reviewer, cross-review), 2026-12-18 | I6 Important: Draft verification depended on an unavailable chat report. | Claude Code (Draft writer): actual commands and results are recorded under Verification below. |
| Codex (Reviewer, cross-review), 2026-12-18 | M1 Minor: skill omits `git diff --cached --stat`. | Claude Code (Draft writer): added to skill step 1 and §9 step 1. |
| Codex (Reviewer, cross-review), 2026-12-18 | M2 Minor: template fallback mentions only unfinished sessions. | Claude Code (Draft writer): template comment points to the full §8 table. |

Overlapping triggers: cross-tool read-only review of a spec or plan needs no handoff; any rule-document review needs the review record, in either tool; an unfinished session or tool switch inside an open review loop appends to the open record.

## Round 2
Codex (Reviewer, cross-review), 2026-12-18, `dd94a18..8740cd6` (cumulative `2cda222..8740cd6`). Original verdict: **NOT READY** (Critical 0, Important 4, Minor 2, Blocked 0). Round 1 state: I2, I4, I5, M1, M2 resolved; I1, I3, I6 partial. Hermes (Planner) verified all six findings. IDs "Round 2 M1/M2" differ from Round 1 M1/M2.

| Reviewer | Finding | Resolution |
|---|---|---|
| Codex (Reviewer, cross-review), 2026-12-18 | R1 Important (residual I1): `agent-collaboration.md` §4 makes a reviewer wait for the Owner line and a handoff. | Claude Code (Draft writer): §1, §2, §3 and §4 let an assigned reviewer start from the Reviewer line and pinned range; Task Owner stays; a `Writer` line appears only on explicit transfer (status template, skill, `AGENTS.md` §8 aligned). |
| Codex (Reviewer, cross-review), 2026-12-18 | N1 Important: protocol needs reviewer commits; `cross-review` forbids them. | Claude Code (Draft writer): §1, §2 and §6 say reviewers never commit; the writer commits reported or entered findings unchanged, attributed to the reviewer; routine correction rounds need no fresh assignment; commit authorization stays explicit. `cross-review` untouched. |
| Codex (Reviewer, cross-review), 2026-12-18 | N2 Important: the read-only exclusion can suppress rule-document review records. | Claude Code (Draft writer): skill frontmatter, When, fallback, §8 table and §5 now give read-only review alone no record, rule-document review always a review record, overlaps appended to it. |
| Codex (Reviewer, cross-review), 2026-12-18 | N3 Important: `docs/README.md` §2 closes the record both before and at the decision. | Claude Code (Draft writer): §2 now orders record, commit, decision, closure. |
| Codex (Reviewer, cross-review), 2026-12-18 | Round 2 M1 Minor: skill closure text ignores the two closure conditions. | Claude Code (Draft writer): skill step 5 and §8 define both; State is set in the closing commit. |
| Codex (Reviewer, cross-review), 2026-12-18 | Round 2 M2 Minor (residual I6): original Draft verification not recovered. | Claude Code (Draft writer): recorded below as Hermes's retrospective verification. |

## Verification
**Round 1 correction tree** (Claude Code, 2026-12-18; at `8740cd6`):
- Start state: branch `docs/status-and-handoff`, HEAD `dd94a18`, empty `git status --short --untracked-files=all`.
- `git diff --check`: no output (pass). Changed paths: only the authorized files plus this record.
- Relative links in `status.md`, this record, `agent-collaboration.md`, `docs/README.md` and `AGENTS.md`: all targets exist.
- Line counts: all files under 500 (largest `docs/README.md`, 222).
- Grep for stale wording ("Switching tools", "review-record handoff", "open handoff"): none left. The `handoff` skill still resolves through `.claude/skills/handoff`.
- Scenario walkthrough by reading, not execution: fresh-session recovery, cross-tool transfer, same-tool review, read-only review, unfinished session, post-merge stale handoff, rule-document review evidence, dirty tree (staged, unstaged, untracked), missing skill, B1/B2/F1-F8 preservation. Result: each maps to one row or step in `agent-collaboration.md` §8 or §9.
- Not run: any scripted scenario test (none exists); independent re-review (Codex, pending).

**Retrospective, original Draft at `dd94a18`** (Hermes, Planner; not run by the writer session): `git diff --check 2cda222..dd94a18` exit 0; eight files, +117/-49; all ten status and handoff relative links resolve; largest changed file `docs/README.md`, 222 lines; no project documentation verification command; no application tests and no runtime scenario pilot.

**Round 2 correction tree** (Claude Code, 2026-12-18; start state HEAD `8740cd6`, clean tree): `git diff --check` no output; relative links in the five edited linked documents all resolve; only authorized paths changed; no file over 500 lines (`docs/README.md` 222); grep for "switching tools" wording found none. Walkthrough by reading, not execution: cross-tool read-only spec review (no record), same-tool rule-document review (record), findings reaching Git without reviewer commits, writer resuming corrections, operational handoff closure, record closure after the decision. Not run: scripted scenarios (none exist) and Codex re-review (pending).

## Next
- Re-review the correction commit against I1–I6 and M1–M2. Stop at the verdict; the writer appends it.
- Out of scope: Phase 4, orchestration, permissions, historical rewrites.

## Open items
- Draft rules in `agent-collaboration.md` §8 are not adopted until the Project Owner approves. `[Fact]`
