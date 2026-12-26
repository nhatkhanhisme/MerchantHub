---
name: handoff
description: "Use in MerchantHub only when writing transfers to another agent, a session ends with unfinished work, or a rule-document review needs its review record (always, read-only or not). Read-only review and resuming as the same effective writer need none. Prepares the handoff facts; writes the note and updates status.md only when you may edit shared records."
---

# Handoff

Writes `docs/07-progress/handoffs/YYYY-MM-DD-<topic>.md` and, when the assignment transfers writing, hands it over. Protocol: `docs/06-engineering/agent-collaboration.md`, which owns the ownership and transfer rules.

## When
Only in the cases of the table in `docs/06-engineering/agent-collaboration.md` §8: a transfer of writing or an unfinished session (new file), or a rule-document review (one review record per unit). Read-only review alone, and resuming as the same effective writer after an interruption (§1), need none, but a rule-document review always has its review record. If a review record is open, append a labelled round or section there, including any transfer or unfinished session; never add a file. A closed file is never edited.

## Steps
On a claimed parallel branch, do steps 1 and 3 as facts in your result and your branch commit message, commit only your branch work if authorized, and stop; the main-checkout writer does steps 2, 4 and 5 (`agent-collaboration.md` §4).
1. **Collect facts, do not recall them.**
   - `git branch --show-current`, `git rev-parse HEAD`, `git status --short --untracked-files=all` (staged, unstaged, untracked)
   - `git log --oneline develop..HEAD`
   - `git diff --stat develop...HEAD`, plus `git diff --cached --stat` (staged) and `git diff --stat` (unstaged)
   - Verification actually run this session and its result. If none ran, write "not run" and why.
2. **Open or append.** No open record: copy `docs/_templates/handoff.md` to `docs/07-progress/handoffs/<today>-<topic>.md` (suffix `-2` if it exists), remove the template comment, set State to Open. Open record: append a labelled section and keep earlier text.
3. **Fill every field,** including base, HEAD and the working tree: list every uncommitted path, or write "clean". From/to: your tool and the recipient (or "next session"). Role requested: Implementer, Reviewer, Tester or Planner. Decisions: link the document that records each one; never record a decision only in the handoff. Mark unverified claims `[Assumption]`.
4. **Update `docs/07-progress/status.md`:** the "Latest handoff" link, the Reviewer and Review base lines, and the next action. An ordinary transfer of writing sets the Writer line to the recipient; returning it to the Owner removes Writer. On a claimed branch a transfer changes only that claim, even back to the Owner, and leaves Owner and Writer unchanged (`agent-collaboration.md` §§1, 4). Change Owner only if the Project Owner reassigns the task. Read-only review and same-writer resumption change neither.
5. **Commit with the work.** The handoff and the `status.md` change go in the same commit as the work they describe; on a claimed branch, in the main-checkout writer's coordination commit citing the branch work commit (`agent-collaboration.md` §4). The assignment's commit authorization covers it; push and GitHub writes need their own approval. A transferring writer then stops writing; an effective writer awaiting review pauses. Report the path in chat. Closure (`agent-collaboration.md` §§4, 8): an operational handoff closes in the commit that completes its next step, or on a claimed branch in the main-checkout writer's later commit; closing changes no claim or writing authority. A review record closes only in the commit that records the Project Owner's decision; a transfer completed inside it does not close it. Each sets State to Closed in that commit and never changes afterwards.

Follow `AGENTS.md` §10 when attributing work and quoting evidence.

## Without this skill
Fill `docs/_templates/handoff.md` by hand with the same facts, triggers, precedence, authority and closure rules from `agent-collaboration.md` §§1, 4, 8; the protocol is unchanged, and a manual handoff grants no extra authority.

## Never
- Paste diffs or long logs into the handoff; link commits and paths instead.
- Edit a closed handoff.
- Edit `status.md`, a claim or another shared record unless you are the writer allowed to (`agent-collaboration.md` §4).
- Claim tests passed without output from this session.
