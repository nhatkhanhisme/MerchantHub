@AGENTS.md

# Claude Code additions

Status: In Review · Version: v4 · Updated: 2026-12-18

The shared project rules are imported above from `AGENTS.md` and are not restated here. This file holds only what is specific to Claude Code. v1 (Approved 2026-12-13) is in git history.

## Settings
- `.claude/settings.json` is committed: the shared permission policy. Personal overrides go in `.claude/settings.local.json`; personal notes in `CLAUDE.local.md`. Both are git-ignored.
- Never set `disableAllHooks` in project settings. It would turn off the global pre-tool-guard.

## Skills
- Use Superpowers when available; otherwise follow the manual procedures in `AGENTS.md` §7.
- Shared project skills live in `.agents/skills/`. Each `.claude/skills/<name>` is a symlink to `../../.agents/skills/<name>`. Edit the target, never the link. A new shared skill needs a new symlink.

## Harness specifics
- **Discovery:** use Context7, Firecrawl or GitNexus when available and relevant; otherwise use available sources and inspect the repository directly.
- **Code review:** use `/code-review` when available, or `requesting-code-review` or `cross-review` if available. Otherwise request an independent manual review through the Project Owner per `AGENTS.md` §7. Never skip review silently.
- **`/retro`:** do not run it. Ignore the Stop hook's `/retro` suggestion until the skill is fixed in sample-agents.
- **MCP:** Context7, Firecrawl and GitHub are allowed. GitHub writes need the Project Owner's approval first (`AGENTS.md` §4).

## Memory
Claude's persistent memory holds working-style preferences only. Project facts belong in `docs/`.
