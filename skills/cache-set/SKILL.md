---
name: cache-set
description: put_manually, CacheSetCli, agentic_hooks.classifier.cache.sqlite, set cached verdict, classifier verdict, name check, false positive, model_provider, namespace, verdict_events, manual override
---

# Cache set

- Each kind of cache has its own command that sets a cached classifier verdict by hand: `python -m agentic_hooks.classifier.cache.sqlite`, `.mysql` or `.postgres`. They are for the user only. Claude never runs them, and `permissions.deny` rules for `Bash(*agentic_hooks.classifier.cache.sqlite*)`, `mysql` and `postgres` block them.
- The command is the one of the cache the check uses: `sqlite` unless the check's `cache` config names another type. A new kind of cache brings its own command by subclassing `CacheSetCli` (in `put_manually`) next to itself.
- When a check keeps flagging a name or class that is correct, fix it by renaming first. If the name cannot change, give the user the command and ask them to run it.
- Give the user the whole command, ready to paste, with `--model-provider`, `--namespace`, `--source` and `--verdict` filled in.
- `--model-provider` and `--namespace` are the ones the check builds its cache with, so any check works, including a new one:

  | Check | `--model-provider` | `--namespace` |
  | --- | --- | --- |
  | names | `agentic_hooks.hooks.name_check.NameFormProvider` | `NameForm` |
  | classes | `agentic_hooks.hooks.dto_method_check.ClassCriteria` | `ClassCriteria` |
  | validators | `agentic_hooks.hooks.dto_method_check.ValidatorCriteria` | `ValidatorCriteria` |
  | actions | `agentic_hooks.hooks.stop_typeguard_actions.ActionCriteria` | `ActionCriteria` |

- `--source` is what the check asks about: the bare identifier for `names`, the class source for the others. Formatting and comments do not matter.
- `--verdict` is JSON of the check's verdict model. For `names` it is `{"verb": <probability>}`: `1` is certainly a verb, `0` certainly a noun, and `0.4` a 60-40 noun-verb split.
- `--connector.<option>` sets where the database is, such as `--connector.path` for `sqlite`. Leave them out to use the defaults and the `MYSQL_` and `POSTGRES_` environment variables.
- Every database is insert-only. A set appends an event and the latest one wins, so a wrong value is corrected by setting another one.
- The command prints the verdict it stored and exits 1 when the verdict does not fit the model or the database fails.

```
uv run --project .claude/shared/hooks --extra postgres python -m agentic_hooks.classifier.cache.postgres \
  --model-provider agentic_hooks.hooks.name_check.NameFormProvider --namespace NameForm \
  --source max_level --verdict '{"verb": 0.4}'
```
