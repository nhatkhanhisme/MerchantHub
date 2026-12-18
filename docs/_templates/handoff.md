<!--
Template: session handoff. Copy to docs/07-progress/handoffs/YYYY-MM-DD-<topic>.md.
Owner: Project Owner. Class: Living (docs/README.md §2). IDs: cites PLAN, TASK and ADR IDs, defines none.
Write it only in the cases in docs/06-engineering/agent-collaboration.md §8 (transfer of writing, unfinished session, rule-document review record), then link it from status.md.
Record decisions in their owning document, not here. Delete this comment.
-->
# Handoff: <topic>

| Field | Value |
|---|---|
| Class | Living (see `docs/README.md` §2) |
| State | Open or Closed (a closed file is never edited) |
| Date | YYYY-MM-DD |
| Branch | `<branch>` (from `develop`, <pushed or not>) |
| From → to | <tool and role> → <tool and role, or "next session"> |
| Role requested | <Implementer / Reviewer / Tester / Planner> |
| Base / HEAD | `<base commit>` / `<HEAD at handoff>` |
| Working tree | <clean, or each uncommitted path as staged, unstaged or untracked, and who owns it> |
| Status snapshot | [status.md](../status.md) |

## Objective
<What the session set out to do.>

## Done
- <item> (`<commit>`)

## Files changed
- `<path>`: <one line on what changed>

## Verification
- `<command>`: <result>, or "not run" and why

## Decisions
<Links to the documents that record them, or "none".>

## Next
- <first concrete step, with its scope and its stop point>
- Out of scope: <…>

## Open items
- <item> — `[Fact]` / `[Assumption]` as needed

## Cautions for the next session
- <what could go wrong and how to avoid it>
