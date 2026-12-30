---
name: cache-set
description: put_manually, CacheSetCli, agentic_hooks.classifier.cache.sqlite, set cached verdict, classifier verdict, name check, false positive, model_provider, namespace, verdict_events, manual override, set_verdict.sh, return narrowing, parameter widening
---

# Cache set

Sets a cached classifier verdict by hand. The user runs it; Claude does not.

## Default: the script

Each check reads its own namespace, so use the script of the check that flagged the code. Give the user one line, from the repo root:

| Check that flagged | Command, after `bash .claude/shared/hooks/scripts/` |
| --- | --- |
| classes, validators and actions | `branded_action_check/set_verdict.sh <file>` |
| returns a wider type than it returns | `return_narrowing_check/set_verdict.sh <method> <file>...` |
| takes a concrete container | `parameter_widening_check/set_verdict.sh <file> <Class.method>` |

- `<file>` is the path of the file the check flagged, such as `py_travian/actions/_schedule_building.py`.
- The return narrowing script sets every method of that name in each file, so several files with the same method take one line: `return_narrowing_check/set_verdict.sh perform <file> <file>`.
- Every script sets 0, which means no problem. Another value means editing the script.
- The return narrowing and parameter widening verdicts are stored against one method's code, so editing the method needs a new verdict.
- The names check has no script yet.

## What the scripts run

A script calls the cache's set command, `python -m agentic_hooks.classifier.cache.<type>`, with the options below. `<type>` is the cache the check uses: `sqlite`, `mysql` or `postgres`. Each type subclasses `CacheSetCli` in `put_manually`.

| Check | `--model-provider` | `--namespace` |
| --- | --- | --- |
| names | `agentic_hooks.hooks.name_check.NameFormProvider` | `NameForm` |
| classes, validators and actions | `agentic_hooks.hooks.dto_method_check.FileCriteria` | `FileCriteria` |
| return narrowing | `agentic_hooks.hooks.dto_method_check.ReturnNarrowingCriteria` | `ReturnNarrowingVerdicts` |
| parameter widening | `agentic_hooks.hooks.dto_method_check.ParameterWideningCriteria` | `ParameterWideningVerdicts` |

- `--source`: the bare identifier for names; the whole file for classes, validators and actions; the method alone (`ast.unparse` of its node) for return narrowing and parameter widening. Formatting and comments are ignored.
- `--verdict`: JSON of the check's verdict model. Names: `{"verb": <probability>}`. Files: `data`, `hints`, `redundant_check`, `incomplete_check` and `unbranded`, each a probability from 0 to 1. Return narrowing: `{"narrowable": <probability>}`. Parameter widening: `{"widenable": <probability>}`.
- Writes are append-only, and the latest set wins, so fix a wrong value by setting it again. The command prints the stored verdict and exits 1 if the verdict does not fit the model or the write fails.

## Before setting a verdict

Change the code first: rename a flagged name or class, or annotate the type the check asks for. Set a verdict only when the code cannot change.
