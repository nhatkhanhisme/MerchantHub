# Handoff: Phase 2 portable shared rules

| Field | Value |
|---|---|
| Class | Living |
| Date | 2026-12-17 |
| Branch | `docs/portable-shared-rules` from `develop` at `16520c2`, local only |
| From → to | Hermes (Planner) → Codex (Implementer) via the Project Owner |
| Role requested | Implementer: prepare the documentation Draft |
| Status snapshot | [Status](../status.md) |

## Objective
Make mandatory controls discoverable without personal instructions or plugins. Reduce repeat requests for decisions already covered by a task authorization. Keep the Project Owner in control of scope, risk and approvals.

## Done
Verified Phase 1 integration (PR #3), created the topic branch and mapped the accepted drafting direction to the files below. No rule text has changed.

## Files changed
- `docs/07-progress/status.md`: Phase 1 integration, current assignment and review base.
- This handoff: scope and acceptance checks for the Draft writer.

## Verification
- `git ls-remote --heads origin refs/heads/develop` and `git rev-parse develop origin/develop` agreed on `16520c271964dc166573191e39245665fd47315f`.
- `git diff --exit-code --stat develop HEAD` returned 0 against the Phase 1 tip `689204e` before branching. On the new branch, `git log --oneline develop..HEAD` and `git diff --stat develop...HEAD` were empty before preparation.
- Docs only: no project docs verification command exists. No application tests or tool pilots ran.

## Decisions
The Project Owner accepted the following drafting direction, not a policy change in force. The [approved rules](../../../AGENTS.md), [document gates](../../README.md) and [collaboration protocol](../../06-engineering/agent-collaboration.md) at `16520c2` govern this revision. Put each proposed rule in its owning document.

### Draft scope
1. `AGENTS.md` (v3 Draft, Full): own mandatory limits and manual procedures. Preserve section numbers, privacy anchor, stable constraints and security controls. Reference status for progress and source files for dependency versions and migration state. Keep the Superpowers workflow without requiring plugins to understand its outputs or gates.
2. `CLAUDE.md` (v4 Draft, Full): keep `@AGENTS.md`, settings boundaries, hook protections and review fallback. Remove mandatory personal-file dependencies and installation assumptions.
3. `docs/README.md` (v4 Draft, Full): align change routing with the bounded exceptions below. Preserve separate spec and plan approvals, ADR decisions and the rule-review record requirement.
4. `docs/06-engineering/agent-collaboration.md` (Draft, Light): align the Implementer role, task authorization and finding handling with the shared rules. Preserve Project Owner routing, one writer per branch and separate implementation and review sessions.
5. `docs/_templates/plan.md` (Light): reference shared limits instead of undefined global limits. Preserve example lifecycle fields.

### Boundaries to express in the Draft
- Count additions plus deletions, including new files. Cap bug fixes at 50 changed lines, features and docs-only revisions at 300 changed lines per session, and files at 500 lines. Stop before exceeding a limit. Never split work to evade limits.
- Plan multi-file work. Reproduce bugs and identify the cause. Where tests exist, demonstrate the expected failure, implement the smallest fix and verify it. State actual checks, results and gaps. Provide manual steps for discovery, planning, review, verification and handoff. Stop if a mandatory check or independent review cannot be obtained.
- No separate implementation plan for a bounded fix restoring an approved AC or a bounded refactor preserving behaviour, public contracts, schema and security without new dependencies. Retain issue, regression evidence, review and integration requirements. Clarify and revise missing or incorrect ACs first. No exception for sensitive changes, new behaviour or architectural risk.
- Within explicit task authorization, handle routine checks, evidence and in-scope corrections without repeat requests. Local commits require explicit coverage. Keep one concern per commit and separate review-round commits. Never infer authority to push, write to GitHub, merge, deploy, delete files, change dependencies or expand permissions.
- Escalate Critical findings; verify and independently re-review Important fixes; batch and verify Minor fixes. Refer missing decisions to the Project Owner. Retain mandatory reviews and human oversight of sensitive areas, including middleware and production configuration. Protect local data; prohibit force-push, rewriting shared history and bypassing safeguards.

## Next
After the Project Owner relays this handoff, verify the branch, HEAD, Owner and diff. Preserve the preparation files. Stop on unexplained changes. Draft only the five targets, update current status, then report the diff and checks. Do not commit without explicit authorization.

Check the complete diff including new files, privacy, links, section references, gates and line budget. Walk through missing plugins, missing approval, a bounded AC fix, a contract-changing refactor, failed verification and an unavailable reviewer. Report walkthroughs as such, not runtime tests.

## Open items
- No Draft commit, independent verdict or Phase 2 approval exists. After an authorized Draft commit, review `16520c2..<draft-commit>` independently. The writer records findings and resolutions before approval.
- No numeric refactor-specific limit was agreed. Do not invent one; flag ambiguous boundaries rather than treating them as unlimited.

## Cautions for the next session
- Proposed exceptions and task permissions cannot authorize this Draft or its commit. Never approve your own work.
- No application code, product changes, historical handoff edits, skill or tool configuration edits, trust changes, agent dispatch, new dependencies, external writes or Phase 3-8 work.
