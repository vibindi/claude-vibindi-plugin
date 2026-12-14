# claude-vibindi-plugin

Personal Claude Code plugin (`vibindi`): reusable skills, subagents, commands, and hooks.

## Layout
- `.claude-plugin/plugin.json` — manifest
- `skills/<name>/SKILL.md` — skills
- `agents/<name>.md` — subagents
- `commands/<name>.md` — slash commands
- `hooks/hooks.json` — hooks

## Conventions
- Bump `version` in `.claude-plugin/plugin.json` on every change that should reach installed users (installs are cached by version). Minor bump for new skills/agents/commands, patch for fixes.
- (add more as they emerge)
