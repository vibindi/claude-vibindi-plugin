# claude-vibindi-plugin
🧩 Claude Code plugin with the skills, subagents, commands, and hooks I use.

## Install

This repo is both a plugin and a single-plugin marketplace, so you add the repo as a marketplace and then install the plugin from it. Inside Claude Code:

```
/plugin marketplace add vibindi/claude-vibindi-plugin
/plugin install vibindi@vibindi
```

Or add the full URL: `/plugin marketplace add https://github.com/vibindi/claude-vibindi-plugin`

Or from your terminal, without opening Claude Code:

```bash
claude plugin marketplace add vibindi/claude-vibindi-plugin
claude plugin install vibindi@vibindi
```

To pick up new changes later:

```
/plugin marketplace update vibindi
```

(terminal: `claude plugin marketplace update vibindi`)

## Try locally (without installing)

```bash
claude --plugin-dir /Users/vbindiga/Documents/claude-vibindi-plugin
```

See `CLAUDE.md` for the layout and conventions.
