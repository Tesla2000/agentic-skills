# agentic-skills

Shared Claude Code skills: python style, pydantic, services, testing, skill authoring. This repository is a single-plugin Claude Code marketplace. Each project that wants these shared settings mounts it as a git submodule under `.claude/shared/skills` and enables the plugin in its `.claude/settings.json`, so the same content is available in every project without copying files. Project-specific skills stay in the project's own `.claude/` directory; only content that applies to all projects belongs here.

Install from GitHub with a marketplace add and install:

```
/plugin marketplace add Tesla2000/agentic-skills
/plugin install agentic-skills@agentic-skills
```

Or mount it as a submodule and point the project settings at it:

```bash
git submodule add -b main git@github.com:Tesla2000/agentic-skills.git .claude/shared/skills
```

```json
"extraKnownMarketplaces": {"agentic-skills": {"source": {"source": "directory", "path": "./.claude/shared/skills"}}},
"enabledPlugins": {"agentic-skills@agentic-skills": true}
```

After changing this repository, bump `version` in `.claude-plugin/plugin.json` and run `claude plugin marketplace update agentic-skills` so the plugin cache picks up the change.
