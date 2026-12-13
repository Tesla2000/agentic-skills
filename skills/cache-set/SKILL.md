---
name: cache-set
description: cache_set, agentic_hooks.cache_set, set cached verdict, classifier verdict, name check, false positive, VerdictTopic, verdict_events, manual override
---

# Cache set

- `python -m agentic_hooks.cache_set` sets a cached classifier verdict by hand. It is for the user only. Claude never runs it, and a `permissions.deny` rule for `Bash(*agentic_hooks.cache_set*)` blocks it.
- When a check keeps flagging a name or class that is correct, fix it by renaming first. If the name cannot change, give the user the command and ask them to run it.
- Give the user the whole command, ready to paste, with `--check`, `--source` and `--verdict` filled in.
- `--check` is `names`, `classes`, `validators` or `actions`.
- `--source` is what the check asks about: the bare identifier for `names`, the class source for the others. Formatting and comments do not matter.
- `--verdict` is JSON of the check's verdict model. For `names` it is `{"verb": <probability>}`: `1` is certainly a verb, `0` certainly a noun, and `0.4` a 60-40 noun-verb split.
- `--cache` is the cache config as JSON. Leave it out to use the default, `postgres` when `POSTGRES_URL` is set and `sqlite` otherwise.
- Every database is insert-only. A set appends an event and the latest one wins, so a wrong value is corrected by setting another one.
- The command prints the verdict it read back and exits 1 when the verdict does not fit the model or the database fails.

```
uv run --project .claude/shared/hooks --extra postgres python -m agentic_hooks.cache_set \
  --check names --source max_level --verdict '{"verb": 0.4}'
```
