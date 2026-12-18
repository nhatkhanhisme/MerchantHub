---
name: handoff
description: Use in MerchantHub only when switching tools (Claude Code to Codex or back) or ending a session with unfinished work. Not for a review loop within one tool: update the Owner line in status.md instead. Writes the handoff note from the template and updates status.md.
---

# Handoff

Writes `docs/07-progress/handoffs/YYYY-MM-DD-<topic>.md` and transfers task ownership. Protocol: `docs/06-engineering/agent-collaboration.md`.

## When
Only when the next writer or reviewer uses another tool, or a session ends with unfinished work, or for the review-record handoff of a rule-document review. Within one tool's review loop, update `status.md` and skip the handoff. Keep one open file per unit: extend it instead of adding one per round. Table: `docs/06-engineering/agent-collaboration.md` §8.

## Steps
1. **Collect facts, do not recall them.**
   - `git branch --show-current`, `git rev-parse HEAD`, `git status --short` (staged, unstaged, untracked)
   - `git log --oneline develop..HEAD`
   - `git diff --stat develop...HEAD` plus `git diff --stat` for uncommitted changes
   - Verification actually run this session and its result. If none ran, write "not run" and why.
2. **Copy** `docs/_templates/handoff.md` to `docs/07-progress/handoffs/<today>-<topic>.md`. If that file already exists, add a suffix (`-2`). Remove the template comment.
3. **Fill every field,** including base, HEAD and the working tree: list every uncommitted path, or write "clean". From/to: your tool and the recipient (or "next session"). Role requested: Implementer, Reviewer, Tester or Planner. Decisions: link the document that records each one; never record a decision only in the handoff. Mark unverified claims `[Assumption]`.
4. **Update `docs/07-progress/status.md`:** the "Latest handoff" link, the Owner line under Active work (set to the recipient, or "none"), and the next action.
5. **Commit with the work.** The handoff and the `status.md` change go in the same commit as the work they describe. The assignment's commit authorization covers it; push and GitHub writes need their own approval. Then stop writing to the branch and report the handoff path in chat.

Follow `AGENTS.md` §10 when attributing work and quoting evidence.

## Without this skill
Fill `docs/_templates/handoff.md` by hand with the same facts and steps; the protocol is unchanged.

## Never
- Paste diffs or long logs into the handoff; link commits and paths instead.
- Edit an earlier handoff.
- Claim tests passed without output from this session.
