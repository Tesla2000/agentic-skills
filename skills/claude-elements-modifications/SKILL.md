---
name: claude-elements-modifications
description: settings, claude, hooks, permission, skill, agent, command, rule, CLAUDE.md, memory, plugin, submodule, shared, agentic-hooks, agentic-skills, agentic-agents, agentic-commands, agentic-rules
---

## Settings
Settings require human approval to change. You can suggest settings change by creating settings-proposition.json file and providing user with a `mv` or`cp` command that replaces old setting with new once. Write settings to settings.json file

## Shared vs project-specific
Shared agentic config lives in submodules, one repo per element type:

| Element | Repo | Path in project |
|---|---|---|
| hooks (plugin) | agentic-hooks | `.claude/shared/hooks` |
| skills (plugin) | agentic-skills | `.claude/shared/skills` |
| agents (plugin) | agentic-agents | `.claude/shared/agents` |
| commands (plugin) | agentic-commands | `.claude/shared/commands` |
| rules | agentic-rules | `.claude/rules/shared` |

- A change that applies to all projects is committed in the matching submodule repo. A shared repo never contains project-specific guidelines.
- A project-specific change goes to the project's own `.claude/` (`settings.json`, `rules/`, `skills/`, `agents/`, `hooks/`) or the root `CLAUDE.md`.
- Memories and CLAUDE.md content are project-specific by default. Move them to a shared repo only when the user explicitly asks.
- Shared hooks are declared in the plugin's `hooks/hooks.json` and reference scripts through `${CLAUDE_PLUGIN_ROOT}`, not in `settings.json`.
- Plugins are copied into the plugin cache. After a shared plugin repo changes, bump `version` in its `.claude-plugin/plugin.json` and run `claude plugin marketplace update agentic-<type>`.
