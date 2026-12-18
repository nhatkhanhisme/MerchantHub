---
name: handoff
description: "Use in MerchantHub only when writing transfers to another tool, a session ends with unfinished work, or a rule-document review needs its review record (always, read-only or not). Read-only review alone needs none: update status.md instead. Writes the note from the template and updates status.md."
---

# Handoff

Writes `docs/07-progress/handoffs/YYYY-MM-DD-<topic>.md` and, when the assignment transfers writing, hands it over. Protocol: `docs/06-engineering/agent-collaboration.md`.

## When
Only in the cases of the table in `docs/06-engineering/agent-collaboration.md` §8: a transfer of writing or an unfinished session (new file), or a rule-document review (one review record per unit). Read-only review alone needs none, but a rule-document review always has its review record. If a review record is open, append a labelled round or section there, including any transfer or unfinished session; never add a file. A closed file is never edited.

## Steps
1. **Collect facts, do not recall them.**
   - `git branch --show-current`, `git rev-parse HEAD`, `git status --short --untracked-files=all` (staged, unstaged, untracked)
   - `git log --oneline develop..HEAD`
   - `git diff --stat develop...HEAD`, plus `git diff --cached --stat` (staged) and `git diff --stat` (unstaged)
   - Verification actually run this session and its result. If none ran, write "not run" and why.
2. **Open or append.** No open record: copy `docs/_templates/handoff.md` to `docs/07-progress/handoffs/<today>-<topic>.md` (suffix `-2` if it exists), remove the template comment, set State to Open. Open record: append a labelled section and keep earlier text.
3. **Fill every field,** including base, HEAD and the working tree: list every uncommitted path, or write "clean". From/to: your tool and the recipient (or "next session"). Role requested: Implementer, Reviewer, Tester or Planner. Decisions: link the document that records each one; never record a decision only in the handoff. Mark unverified claims `[Assumption]`.
4. **Update `docs/07-progress/status.md`:** the "Latest handoff" link, the Reviewer and Review base lines, and the next action. A transfer of writing sets the Writer line to the recipient; returning writing to the Owner removes it. Change Owner only if the assignment reassigns the task. Read-only review changes neither.
5. **Commit with the work.** The handoff and the `status.md` change go in the same commit as the work they describe. The assignment's commit authorization covers it; push and GitHub writes need their own approval. A transferring writer then stops writing; an effective writer awaiting review pauses. Report the path in chat. Closure: an operational handoff closes in the commit that completes its next step; a review record closes in the commit that records the Project Owner's decision. Each sets State to Closed in that commit and never changes afterwards.

Follow `AGENTS.md` §10 when attributing work and quoting evidence.

## Without this skill
Fill `docs/_templates/handoff.md` by hand with the same facts, triggers, precedence and closure rules from `agent-collaboration.md` §8; the protocol is unchanged.

## Never
- Paste diffs or long logs into the handoff; link commits and paths instead.
- Edit a closed handoff.
- Claim tests passed without output from this session.
