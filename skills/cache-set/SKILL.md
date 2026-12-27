---
name: cache-set
description: put_manually, CacheSetCli, agentic_hooks.classifier.cache.sqlite, set cached verdict, classifier verdict, name check, false positive, model_provider, namespace, verdict_events, manual override
---

# Cache set

Sets a cached classifier verdict by hand. The user runs it; Claude does not.

## Default: the script

- Give the user this one line, from the repo root:

  ```
  bash .claude/shared/hooks/scripts/branded_action_check/set_verdict.sh <file>
  ```

  `<file>` is the path of the file the check flagged, such as `py_travian/actions/_schedule_building.py`.
- This script covers the file checks (classes, validators and actions). It sets all five verdicts to 0, which means no problem. A file that needs another value means editing the script.
- The names check has no script yet.

## What the script runs

The script calls the cache's set command, `python -m agentic_hooks.classifier.cache.<type>`, with the options below. `<type>` is the cache the check uses: `sqlite`, `mysql` or `postgres`. Each type subclasses `CacheSetCli` in `put_manually`.

| Check | `--model-provider` | `--namespace` |
| --- | --- | --- |
| names | `agentic_hooks.hooks.name_check.NameFormProvider` | `NameForm` |
| classes, validators and actions | `agentic_hooks.hooks.dto_method_check.FileCriteria` | `FileCriteria` |

- `--source`: the bare identifier for names; the whole file for the others. Formatting and comments are ignored.
- `--verdict`: JSON of the check's verdict model. Names: `{"verb": <probability>}`. Files: `data`, `hints`, `redundant_check`, `incomplete_check` and `unbranded`, each a probability from 0 to 1.
- Writes are append-only, and the latest set wins, so fix a wrong value by setting it again. The command prints the stored verdict and exits 1 if the verdict does not fit the model or the write fails.

## Before setting a verdict

If a check keeps flagging a correct name or class, rename it first. Set a verdict only when the name cannot change.
