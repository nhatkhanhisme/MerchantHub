@AGENTS.md

# Claude Code additions

Status: In Review · Version: v3 · Updated: 2026-12-17

The shared project rules are imported above from `AGENTS.md` and are not restated here. This file holds only what is specific to Claude Code. v1 (Approved 2026-12-13) is in git history.

## Global rules
Change-size limits, commit, verification and secret-hygiene rules come from `~/.claude/CLAUDE.md`. They are not restated here.

## Settings
- `.claude/settings.json` is committed: the shared permission policy. Personal overrides go in `.claude/settings.local.json`; personal notes in `CLAUDE.local.md`. Both are git-ignored.
- Never set `disableAllHooks` in project settings. It would turn off the global pre-tool-guard.

## Skills
- Superpowers is installed at user level.
- Shared project skills live in `.agents/skills/`. Each `.claude/skills/<name>` is a symlink to `../../.agents/skills/<name>`. Edit the target, never the link. A new shared skill needs a new symlink.

## Harness specifics
- **Discovery:** Context7 for library docs, Firecrawl for research, GitNexus once code exists.
- **Code review:** built-in `/code-review`. Check that it is available before invoking it. If it is not, say so and use `requesting-code-review`, or ask the Project Owner for a `cross-review` by Codex. Never skip review silently.
- **`/retro`:** do not run it. Ignore the Stop hook's `/retro` suggestion until the skill is fixed in sample-agents.
- **MCP:** Context7, Firecrawl and GitHub are allowed. GitHub writes need the Project Owner's approval first (`AGENTS.md` §4).

## Memory
Claude's persistent memory holds working-style preferences only. Project facts belong in `docs/`.
