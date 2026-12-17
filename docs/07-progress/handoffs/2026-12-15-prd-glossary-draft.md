# Handoff: PRD and glossary draft

| Field | Value |
|---|---|
| Class | Living (see `docs/README.md` §2) |
| Date | 2026-12-15 |
| Branch | `docs/prd` (from `chore/agent-infra`; files uncommitted, not pushed) |
| From → to | Claude → Codex |
| Role requested | Reviewer |
| Status snapshot | [status.md](../status.md) |

## Objective
Bootstrap step 4 (`docs/README.md` §9): draft `PRD.md` and `glossary.md` from their templates, using only Khanh's input of 2026-12-15.

## Done
- `PRD.md` §1 vision, §2 goals G1–G3, §6 principles and Open questions filled from Khanh's input and tagged `[Decided]`.
- §3 personas, §4 journeys, §7 metrics and the Must/Should/Could rule left empty: Khanh gave no input.
- §5 scope rows are `[Proposal]`: capabilities named in §1 only, priorities TBD, no non-goals.
- `glossary.md`: 11 terms the PRD uses, all `[Proposal]` wording.
- Nothing committed.

## Files changed
- `docs/01-product/PRD.md`: new, Draft.
- `docs/00-foundation/glossary.md`: new, Draft.
- `docs/07-progress/status.md`: step 4 state, active work, latest handoff.

## Verification
- Docs: no verification command exists. Links and template conformance checked by reading only.
- `[Assumption]` Relative links resolve (`../00-foundation/constraints.md`, `../../AGENTS.md`). Not checked by a tool.

## Decisions
none. Every open question in the PRD is still open.

## Next
- Codex runs `cross-review` on the two new files (Full gate for PRD, Light for glossary). Check for: invented content, open questions accidentally answered, tag correctness, glossary terms the PRD does not use, definitions that answer an open question.
- Findings go in the PRD's Review section, labelled by reviewer.
- Out of scope: committing, ADRs, SRS, answering open questions.

## Open items
- Khanh cited "CLAUDE.md §1" for the AI-assisted marketing question. That text now lives in `AGENTS.md` §1; the PRD links there. `[Fact]`
- The PRD adds one question of its own (empty personas, journeys, priority rule, metrics), marked `[Proposal]`.
- Principle 2's inline question is also listed under Open questions so it is not lost. `[Fact]`

## Cautions for the next session
- `docs/prd` still carries the unmerged `chore/agent-infra` commits; merge order is Khanh's call.
- Do not fill the empty sections without Khanh's input.
