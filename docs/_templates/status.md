<!--
Template: status. Lives at docs/07-progress/status.md.
Owner: Project Owner. Class: Living (docs/README.md §2). IDs: cites PLAN and TASK IDs, defines none.
A snapshot, not a history. Link issues and the board; never copy them. Update at the end of every task.
Delete this comment.
-->
# Status

| Field | Value |
|---|---|
| Class | Living (see `docs/README.md` §2) |
| Updated | YYYY-MM-DD |
| Latest handoff | [YYYY-MM-DD-<topic>](handoffs/YYYY-MM-DD-<topic>.md) |

## Phase
<Current phase in one line.>

## Active work
- **Branch:** `<branch>`, created from `develop`. <Pushed or not; merge state.>
- **Task:** <TASK-ID or short description>.
- **Mode:** <Direct; or Orchestrated by <tool>, with the authorization's scope and source> (`docs/06-engineering/agent-orchestration.md` §2).
- **Plan:** <link to plan and its GitHub issue, or "none" with the reason>.
- **Owner:** <Task Owner, or "none"> (`docs/06-engineering/agent-collaboration.md`).
- **Reviewer:** <agent, read-only, starts from this line and the review base, or "none">.
- **Writer:** <optional writing override; omit while writing is with the Owner. Effective writer = Writer if present, otherwise Owner; a valid parallel claim names the writer for its branch only (`docs/06-engineering/agent-collaboration.md` §4)>.
- **Review base:** <commit or range under review and what the review covered, or "none">.
- **Working tree:** <clean, or the known uncommitted paths and their owner>.

## Decisions in force
- <decision, its boundary and a link to its record>

## Bootstrap progress (until step 8 of `docs/README.md` §9 is done)
| Step | Item | State |
|---|---|---|
| <n> | <item> | <state> |

## Board and roadmap
<Links to the GitHub Project, open plan issues and `roadmap.md`. Never copy their content.>

## Blockers
<None, or each blocker with what unblocks it.>

## Pending decisions
- <decision or action>

## Next action
<One concrete step the next session starts with.>
