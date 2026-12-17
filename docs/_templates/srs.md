<!--
Template: SRS. Copy to docs/02-requirements/SRS.md.
Owner: Project Owner. Gate: Full (docs/README.md §2); the ID registry is Living, a new AREA code is Light.
IDs: NFR-<AREA>-<nn> (AREA SYS for system-wide). R1 labels below are document-local, not stable IDs. Holds the AREA and ID registry (docs/README.md §6).
A value that depends on an open ADR is written TBD (ADR-nnnn).
A removed NFR keeps its ID and gets "(Retired)" in front of its text (§6).
Mark non-approved content with fact markers (docs/README.md §1). Delete this comment.
-->
# Software Requirements Specification

| Field | Value |
|---|---|
| Status | Draft |
| Owner | Project Owner |
| Approved | — |
| Updated | YYYY-MM-DD |
| Depends on | [PRD](../01-product/PRD.md), [ADRs](../03-architecture/decisions/) |

## 1. Actors
| Actor | From persona (PRD §3) | Description |
|---|---|---|
| <actor> | <persona> | <what it does in the system> |

## 2. Non-functional requirements
| ID | Requirement | Measure | Source |
|---|---|---|---|
| NFR-SYS-01 | <quality the system must have> | <checkable threshold> | <PRD goal, constraint or ADR> |

## 3. External interfaces
| Interface | Direction | Purpose | Mechanism (ADR link) |
|---|---|---|---|
| <system> | in / out | <why> | TBD (ADR-nnnn) |

## 4. Cross-cutting rules
| # | Rule | Mechanism (ADR link) |
|---|---|---|
| R1 | <rule every feature obeys> | TBD (ADR-nnnn) |

## 5. ID registry
Bump the next free number in the same commit that uses it. Only one branch edits this table at a time.

| AREA | Meaning | Next FR | Next BR | Next UC | Next AC | Next NFR |
|---|---|---|---|---|---|---|
| SYS | System-wide | — | — | — | — | 01 |

## Open questions
- <question> — responsible role, needed by

## Review
| Reviewer | Finding | Resolution |
|---|---|---|
| <tool> (Reviewer, <skill>), <date> | | |
