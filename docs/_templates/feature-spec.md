<!--
Template: feature spec. Copy to docs/02-requirements/features/<AREA>-<name>.md.
Owner: Project Owner. Gate: Full; review is the brainstorming builder check, then requesting-code-review or cross-review (docs/README.md §2).
IDs: FR-, BR-, UC-, AC-<AREA>-<nn>. Register the AREA first (SRS registry, Light gate). Bump the next-free numbers in the same commit that adds the IDs.
Normative content is FR, BR, UC and AC only. Every FR, BR and UC maps to at least one AC (§7).
Gaps go to Open questions, never into a guess.
A removed item keeps its ID and gets "(Retired)" in front of its text. A changed AC gets a new ID; retire the old one (§6).
Mark non-approved content with fact markers (§1). Delete this comment.
-->
# <AREA>: <Feature name>

| Field | Value |
|---|---|
| Status | Draft |
| Owner | Project Owner |
| Approved | — |
| Updated | YYYY-MM-DD |
| AREA | <AREA> |
| Issues | <GitHub issue links> |
| Depends on | [PRD](../../01-product/PRD.md) <section>, [SRS](../SRS.md) <section>, [glossary](../../00-foundation/glossary.md) |

## Summary
<What the feature lets which actor do, and the PRD goal it serves.>

## Functional requirements
| ID | Requirement | ACs |
|---|---|---|
| FR-<AREA>-01 | The system shall <behaviour>. | AC-<AREA>-01 |

## Business rules
| ID | Rule | ACs |
|---|---|---|
| BR-<AREA>-01 | <rule that holds regardless of UI or API> | AC-<AREA>-02 |

## Use cases
### UC-<AREA>-01: <actor> <goal>
- **Actor:** <SRS actor>
- **Preconditions:** <state before>
- **Main flow:** 1. <step>
- **Alternate flows:** <n>a. <condition>: <step>
- **Postconditions:** <state after>
- **ACs:** AC-<AREA>-01

## Acceptance criteria
| ID | Given | When | Then |
|---|---|---|---|
| AC-<AREA>-01 | <context> | <action> | <observable outcome> |

## Open questions
- <question> — responsible role, needed by

## Review
| Reviewer | Finding | Resolution |
|---|---|---|
| <tool> (Builder, brainstorming), <date> | | |
| <tool> (Reviewer, <skill>), <date> | | |

## Notes for planning (non-normative)
<Technical ideas from brainstorming. writing-plans moves them into the plan's "Technical approach (draft)" and deletes this section.>
