---
name: cache-set
description: put_manually, CacheSetCli, agentic_hooks.classifier.cache.sqlite, set cached verdict, classifier verdict, name check, false positive, model_provider, namespace, verdict_events, manual override
---

# Cache set

Sets a cached classifier verdict by hand. The user runs it; Claude does not.

- Command: `python -m agentic_hooks.classifier.cache.<type>`, where `<type>` is the cache the check uses: `sqlite`, `mysql` or `postgres`. Each type subclasses `CacheSetCli` in `put_manually`.
- Template:

  ```
  uv run --project .claude/shared/hooks python -m agentic_hooks.classifier.cache.<type> --model-provider <provider> --namespace <namespace> --source <source> --verdict '<json>'
  ```

  Add `--extra postgres` for the postgres command. Connection options such as `--connector.path` are optional.

- `--model-provider` and `--namespace` come from the check:

  | Check | `--model-provider` | `--namespace` |
  | --- | --- | --- |
  | names | `agentic_hooks.hooks.name_check.NameFormProvider` | `NameForm` |
  | classes, validators and actions | `agentic_hooks.hooks.dto_method_check.FileCriteria` | `FileCriteria` |

- `--source`: the bare identifier for names; the whole file for the others, passed as `"$(cat <path>)"` from the repo root. Formatting and comments are ignored.
- `--verdict`: JSON of the check's verdict model. Names: `{"verb": <probability>}`. Files: `data`, `hints`, `redundant_check`, `incomplete_check` and `unbranded`, each a probability from 0 to 1.
- Writes are append-only, and the latest set wins, so fix a wrong value by setting it again. The command prints the stored verdict and exits 1 if the verdict does not fit the model or the write fails.
- Give the user one short line to run. If the command is long, put it in a script under `.claude/shared/hooks/scripts/<check>/` and give that line. A long command pasted from a wrapped terminal breaks at the wrap.
- If a check keeps flagging a correct name or class, rename it first. Set a verdict only when the name cannot change.
