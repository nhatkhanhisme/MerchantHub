# Handoff: documentation system setup

| Field | Value |
|---|---|
| Class | Living (see `docs/README.md` §2) |
| Date | 2026-12-13 |
| Branch | `chore/ai-workflow-restructure` (from `develop`, not pushed) |
| Status snapshot | [status.md](../status.md) |

## Objective
Set up MerchantHub's documentation system and CLAUDE.md, aligned with Khanh's sample-agents harness. The work runs in stops; each stop ends with Khanh's approval.

## Done
- **Reset:** `develop` holds a clean Spring Boot 4.0.7 skeleton (`c282084`) plus a Testcontainers PostgreSQL setup (`c6883c8`).
- **Stop 0:** harness inventory.
- **Stop 1:** `.claude/` git-ignored (`a30c453`); CLAUDE.md v0 (`58b2c33`); `postgres:18` pinned (`95df0b3`, `80305fe`); `spring-boot:test-run` verified to start.
- **sample-agents issues #1–#6** created with label `harness`: https://github.com/nhatkhanhisme/sample-agents/issues
- **Stop 2:** documentation architecture proposal with a `sonnet-reviewer` round (`54846ea`).
- **Stop 3:** `docs/README.md` Approved (`27c9e56`, amended in `9a2110a`); CLAUDE.md v1 (`6461131`), Approved in `64c37c1`.

## Decisions (Khanh, 2026-12-13)
Recorded in `docs/README.md` and CLAUDE.md. Not restated here.

## Next: Stop 4, templates
- Create `docs/_templates/` with templates for every **Now** document in `docs/README.md` §4 (constraints, glossary, PRD, SRS, status), plus:
    - feature spec, ending with "Notes for planning (non-normative)"
    - implementation plan, with "Technical approach (draft)", task breakdown, Review section and verification evidence
    - ADR
    - session handoff
- Each template states its owner, its status line (or Living class) and the IDs it uses (`docs/README.md` §6).
- One commit. Then stop for Khanh's review.
- Out of scope: real requirements, PRD content, placeholder documents, application code.

## Open items
- **sample-agents #7:** Khanh's proposed title blamed pre-compact snapshots. `[Fact]` The project memory folder was empty. `[Assumption]` Subagents received the CLAUDE.md loaded at session start (the pre-reset file). A reworded title was proposed and awaits Khanh.
- **Leftover local branches** `backup/before-reset` and `docs/spec-rewrite`: Khanh deletes them himself (pre-tool-guard blocks `branch -D`).
- **Merge** of this branch into `develop`: Khanh's decision.

## Cautions for the next session
- Run `sonnet-reviewer` only in a session started after CLAUDE.md v1 was committed. If in doubt, paste CLAUDE.md's current text into the reviewer prompt.
- Context7 was briefly unreachable during this session; re-check any library fact it could not confirm.
