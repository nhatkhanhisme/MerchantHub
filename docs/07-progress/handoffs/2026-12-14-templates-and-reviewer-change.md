# Handoff: templates and reviewer change

| Field | Value |
|---|---|
| Class | Living (see `docs/README.md` §2) |
| Date | 2026-12-14 |
| Branch | `chore/ai-workflow-restructure` (from `develop`, not pushed) |
| Status snapshot | [status.md](../status.md) |

## Objective
Write the document templates (bootstrap step 2) and retire `sonnet-reviewer` in favour of `superpowers:requesting-code-review`.

## Done
- Templates for constraints, glossary, PRD, SRS, status, feature spec, plan, ADR and handoff (`d7e7fbf`).
- Review of the templates with `requesting-code-review` against `docs/README.md`; findings handled with `receiving-code-review` (`77a8795`). Rejected: "reviewer name" (README was stale until `706464d`), spec "Plans" field, SRS example-row collision.
- `sonnet-reviewer` replaced in README §2 and CLAUDE.md §7 (`706464d`).
- Removed the resolved #7 item from status.md (`1473740`).
- README: `_templates/` gate class Light, and the status sync rule (`eea8f46`).
- CLAUDE.md §7: harness scope line (`c01823f`).
- Global: `~/.claude/agents/sonnet-reviewer.md` deleted.
- sample-agents: #3 closed as not planned; comment added on #7; branch `docs/retire-sonnet-reviewer` (one commit, not pushed) updates `CLAUDE.md` and `README.md`.

## Decisions
Reviewer change and the harness scope: Khanh, 2026-12-14. Recorded in README §2 and CLAUDE.md §7.

## Next
- Khanh reviews `docs/_templates/`. Amend on request.
- After approval: bootstrap step 3, `constraints.md`, from `docs/_templates/constraints.md`.
- Out of scope: PRD content, ADRs, application code.

## Open items
- Merge of `chore/ai-workflow-restructure` into `develop`: Khanh's decision.
- Review and push of sample-agents branch `docs/retire-sonnet-reviewer`: Khanh.
- Docs-only change-size issue for sample-agents: drafted in chat, not posted.
- The 2026-12-13 handoff still names `sonnet-reviewer` and a pending templates step. It is a historical record and was left unchanged on purpose.

## Cautions for the next session
- Docs have no verification command. Say so rather than claim a check passed.
- Check a claim against the file before reporting it.
