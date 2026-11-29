---
name: shared-placement
description: Where new hooks, skills, rules, agents and commands go. Use when adding, moving or creating any of them, so they land in the shared submodules unless the user says the content is project-specific.
---

# Shared placement

Anything new that this work adds (a hook, skill, rule, agent or command) goes into the shared submodule for its kind. Do not keep it in the project's own `.claude/` directory, unless the user says it is project-specific.

## Where each kind goes

| Kind | Shared location |
|------|-----------------|
| Hook script | `.claude/shared/hooks/scripts/<hook>/`: one folder per hook, holding the hook's entry script and the Python modules only that hook uses. A module that serves several hooks goes in a folder named for what it does, such as `edit_payload/`. Register the entry script in `.claude/shared/hooks/hooks/hooks.json` with `${CLAUDE_PLUGIN_ROOT}` |
| Skill | `.claude/shared/skills/skills/<name>/SKILL.md` |
| Agent | `.claude/shared/agents/` |
| Command | `.claude/shared/commands/` |
| Rule | `.claude/rules/shared/` |

Project-specific content stays in the project's own `.claude/` directory. Use that only when the user says so, and say in the final message that the content is project-only.

## Steps

1. Check the user's words for "project-specific" or similar. If they say nothing, treat the content as shared.
2. Put the file in the shared location above. Do not copy it into the project.
3. For a hook, register it in the plugin's `hooks.json` and do not add it to the project's `settings.json`.
4. Group Python files by the hook they serve, not by technical layer (no `cache/` or `utils/` folders). An entry script that imports a sibling folder adds the scripts root to `sys.path` first.
5. Write hook scripts so they do not depend on their own location. Read project paths from `CLAUDE_PROJECT_DIR` (default: the working directory), and check that no two shared scripts share a module name.
6. Bump the plugin version in `.claude-plugin/plugin.json` when a hook changes.
7. Commit inside the submodule on a branch. Do not push unless the user asks. Say which submodule branch holds the commit, and that `claude plugin marketplace update agentic-hooks` is needed before the change takes effect.

## Rules

- A shared hook that needs a project path must not assume it lives under `.claude/hooks`.
- Do not commit the parent repo's submodule pointer without the user's go-ahead, because that pointer refers to a commit that may not be pushed yet.
