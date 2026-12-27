---
name: marketplace-update
description: claude plugin marketplace update, claude plugin update, agentic-hooks, --scope project, --scope user, installed_plugins.json, plugin cache, plugin version, plugin.json, restart Claude Code
---

- `claude plugin marketplace update <name>` refreshes the marketplace catalog only. It does not change the installed plugin.
- `claude plugin update <plugin>@<marketplace>` updates the installed copy. Pass `--scope project` for a project install, and omit it for the user install. A project can have both. Check which one the project loads, and update that one.
- The update only picks up a new version. Bump `version` in `.claude-plugin/plugin.json` whenever the plugin changes, or the installed copy stays on the old code.
- A restart of Claude Code is needed before the installed plugin takes effect. Resuming a session is not enough.
- Installed copies live under `~/.claude/plugins/cache/<marketplace>/<plugin>/<version>/`. Each scope's entry, with its version and install path, is in `~/.claude/plugins/installed_plugins.json`.
- Plugin updates change the user's installed plugin. Ask before running them, or suggest the command with the `!` prefix so the output lands in the conversation.
- Confirm the update by reading the installed version from `installed_plugins.json` and the cached `hooks/hooks.json` for the changed entries.
