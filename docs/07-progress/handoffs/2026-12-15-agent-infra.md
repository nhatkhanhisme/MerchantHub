# Handoff: agent infrastructure

| Field | Value |
|---|---|
| Class | Living (see `docs/README.md` §2) |
| Date | 2026-12-15 |
| Branch | `chore/agent-infra` (from `docs/foundation`, committed, not pushed) |
| From → to | Claude → Khanh, then Codex |
| Role requested | Reviewer |
| Status snapshot | [status.md](../status.md) |

## Objective
One shared instruction source for Claude Code and Codex, a tool-agnostic collaboration protocol, and minimal tool-specific config.

## Done
- `AGENTS.md` holds the shared rules; `CLAUDE.md` v2 imports it with `@AGENTS.md` and keeps only Claude Code specifics.
- Collaboration protocol, two shared skills, `.claude/settings.json`, `.codex/config.toml`, `.gitignore` split for `.claude/` and `.codex/`.
- Removed: the untracked draft `AGENTS.md` with fixed roles, five empty `.agents/*.md` files, the empty `.claude/skills/collaborate`. `codex-desktop-linux/` added to `.git/info/exclude` (local only).

## Files changed
- `AGENTS.md`: new shared entry point.
- `CLAUDE.md`: v2, import plus Claude Code additions.
- `docs/06-engineering/agent-collaboration.md`: new protocol.
- `.agents/skills/handoff/SKILL.md`, `.agents/skills/cross-review/SKILL.md`: new; `.claude/skills/*` symlink to them.
- `.claude/settings.json`, `.codex/config.toml`, `.gitignore`: tool policy.
- `docs/README.md`: ownership, tree and references moved to `AGENTS.md`.
- `docs/_templates/handoff.md`, `docs/_templates/status.md`: from/to, role, files, verification, owner fields.
- `docs/00-foundation/constraints.md`: links C7 and C14 updated (editorial).
- `docs/07-progress/status.md`: active work and waiting items.

## Verification
- JSON/TOML syntax, reference paths, symlinks and `git check-ignore`: checked in the session that wrote this.
- Docs: no verification command exists.
- `[Assumption]` Claude Code follows symlinked skill folders; Codex picks up `.agents/skills/` and `.codex/config.toml` after the project is trusted. Not tested in either tool.

## Decisions
Khanh, 2026-12-15, in chat: track `.claude/settings.json` and `.claude/skills/` only; add the `handoff` and `cross-review` skills; remove the empty `.agents/*.md` files; work on `chore/agent-infra`. Recorded in `AGENTS.md`, `CLAUDE.md` and `docs/06-engineering/agent-collaboration.md` once approved.

## Next
- Khanh reviews the Draft files listed in `status.md` → Waiting on Khanh.
- Optional: Codex runs `cross-review` on this branch's commits (`docs/foundation..chore/agent-infra`) and reports in chat (no Review section exists in these files).
- Out of scope: PRD, ADRs, application code.

## Open items
- Global rules in `~/.claude/CLAUDE.md` (change-size limits, commits, verification) are not visible to Codex. Copy the ones that matter into `~/.codex/AGENTS.md` or into `AGENTS.md`.
- Whether Superpowers is installed for Codex is unknown. Without it, Codex follows the stage outputs in `AGENTS.md` §7 by hand.

## Cautions for the next session
- `chore/agent-infra` branches from `docs/foundation`; merge `docs/foundation` first.
- Edit skills in `.agents/skills/`, never through the `.claude/skills/` links.
