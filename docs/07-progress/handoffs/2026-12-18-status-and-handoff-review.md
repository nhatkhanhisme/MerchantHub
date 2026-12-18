# Handoff: Phase 3 review record

| Field | Value |
|---|---|
| Class | Living |
| State | Open |
| Date | 2026-12-18 |
| Branch | `docs/status-and-handoff` from `develop` at `2cda222`, local only |
| From → to | Claude Code (Draft writer) → Codex (Reviewer) |
| Role requested | Reviewer: independent read-only re-review |
| Base / HEAD | `2cda222` / the correction commit (parent `dd94a18`) |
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

## Verification
Docs only: no project verification command exists, so nothing here is an approval. Run on the correction tree (Claude Code, 2026-12-18):
- Start state: branch `docs/status-and-handoff`, HEAD `dd94a18`, empty `git status --short --untracked-files=all`.
- `git diff --check`: no output (pass). Changed paths: only the authorized files plus this record.
- Relative links in `status.md`, this record, `agent-collaboration.md`, `docs/README.md` and `AGENTS.md`: all targets exist.
- Line counts: all files under 500 (largest `docs/README.md`, 222).
- Grep for stale wording ("Switching tools", "review-record handoff", "open handoff"): none left. The `handoff` skill still resolves through `.claude/skills/handoff`.
- Scenario walkthrough by reading, not execution: fresh-session recovery, cross-tool transfer, same-tool review, read-only review, unfinished session, post-merge stale handoff, rule-document review evidence, dirty tree (staged, unstaged, untracked), missing skill, B1/B2/F1-F8 preservation. Result: each maps to one row or step in `agent-collaboration.md` §8 or §9.
- Not run: any scripted scenario test (none exists); independent re-review (Codex, pending).

## Next
- Re-review the correction commit against I1–I6 and M1–M2. Stop at the verdict; the writer appends it.
- Out of scope: Phase 4, orchestration, permissions, historical rewrites.

## Open items
- Draft rules in `agent-collaboration.md` §8 are not adopted until the Project Owner approves. `[Fact]`
