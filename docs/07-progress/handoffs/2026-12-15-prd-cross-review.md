# Handoff: PRD and agent-rule cross-review

| Field | Value |
|---|---|
| Class | Living (see `docs/README.md` §2) |
| Date | 2026-12-15 |
| Branch | `docs/prd` (stacked on `chore/agent-infra`; not pushed per prior status, remote state not rechecked) |
| From → to | Codex → Claude |
| Role requested | Implementer |
| Status snapshot | [status.md](../status.md) |

## Objective
Review `a3859ee..0bd3cc6` in two units: PRD/glossary against document rules and constraints, and agent-rule changes for consistency and support for review loops without a handoff. Pass findings to Claude for revision.

## Done
- Cross-reviewed the explicit range; `0bd3cc6` is the reviewed HEAD. No commits made this session.
- Unit 1: 1 Important, 1 Minor, 2 Blocked: Khanh. Four new rows in the [PRD Review table](../../01-product/PRD.md#review), uncommitted. Verdict: not ready.
- Unit 2: 1 Important, reported in chat because the affected files have no Review table; preserved below. Verdict: not ready.
- No numerical effort estimates remain in the current PRD/glossary. Historical commits retain them. M3's duration target is a usability metric, not an implementation estimate.

## Files changed
- `docs/01-product/PRD.md`: only four Review rows added by Codex; preserve previous findings and resolutions.
- `docs/07-progress/status.md`: current review outcome, base, recipient and next action.
- This handoff: review evidence and revision instructions.

## Verification
- Docs only: no project verification command exists; application tests were not run because no code changed.
- `git diff --check a3859ee..HEAD` and `git diff --check` during review: no whitespace errors. Git emitted an unrelated LF/CRLF warning for `server/mvnw.cmd`; that file was not modified.
- A Python check during review confirmed only the PRD Review table changed and all relative Markdown links in PRD/glossary resolve.
- Scope-fit feasibility was not independently verified: the supporting estimates were supplied in another chat and audit scope remains undecided.

## Decisions
No new product or workflow decisions. Existing payment decisions and proposals remain in [PRD §5 and Review](../../01-product/PRD.md); document gates remain in [docs/README.md](../../README.md). Khanh explicitly requested this transfer to Claude as Implementer and no commit.

## Next
- Verify and address the two actionable PRD findings; fill their Resolution cells. M1 must distinguish public storefront access from protected tenant access. J3 must distinguish payment completion from order completion.
- Address unit 2 finding: **[Important] `.agents/skills/cross-review/SKILL.md:11–12` — steps 1–2 load the latest handoff and use its range or `develop...HEAD`, never the base in `status.md`. This breaks the new no-handoff loop in `docs/06-engineering/agent-collaboration.md:33` and can use an obsolete handoff range or include unrelated stacked commits. Read the current status base/scope, honor an explicit user range, and treat handoffs as optional historical context. Reconcile the remaining “waits for a handoff” wording in collaboration §4 and related context-loading instructions with that path.**
- Validate the rule changes against AGENTS.md, the collaboration protocol, both shared skills and docs/README.md. Check no-handoff and stale-handoff cases explicitly. Edit skills at `.agents/skills/`, not their Claude symlinks.
- Keep Khanh-only items pending: confirm scope fit/audit coverage in chat and review payment proposals (J3/J4, M1 and glossary terms). Do not treat the agent review as human approval.
- Stop after scoped revisions, verification and recorded resolutions, ready for independent re-review. Do not commit unless Khanh separately asks.
- Out of scope: application code, answering Khanh's open questions, changing decided product scope, rewriting history, push or merge.

## Open items
- `[Fact]` PRD findings are uncommitted changes from this reviewer, intentionally passed to Claude; they are not unexplained concurrent edits.
- `[Fact]` Review base is `a3859ee`; reviewed tip is `0bd3cc6`. Use the explicit base plus subsequent scoped revisions for the next review, not `develop...HEAD`.
- `[Fact]` Human payment review and C1–C2 fit confirmation remain pending; see the two Blocked: Khanh rows in the PRD.

## Cautions for the next session
- The branch includes unrelated, unmerged foundation and agent-infrastructure commits. Keep the review range explicit.
- Preserve `[Decided]` content and Draft statuses; only Khanh approves. Payments remain simulated under constraint C10, including COD.
- Do not write effort estimates to repository files or commit messages. Do not remove historical estimates by rewriting history.
- This handoff and status update are intentionally uncommitted at Khanh's request.
