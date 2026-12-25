---
name: settings-proposal
description: Use when a project config file (.claude/settings.json, .pre-commit-config.yaml, pyproject.toml, or any file under the project) must change but is read-only, so an Edit or Write fails with "Read-only file system" or EBUSY. Writes the complete intended file next to the target as <file>.proposed and gives the user an mv command instead of retrying.
---

# Settings proposal

Some project files are mounted read-only in this container. Retrying the edit never helps, so do not retry it. Produce a proposal the user can copy into place.

## When to use

- An Edit/Write/Bash write to a project config fails with `Read-only file system`, `EBUSY`, or `Permission denied`.
- A stop-gate or hook message says the fix is a change to a file you cannot write.

## Steps

1. Confirm the file is read-only. Check `/proc/self/mountinfo` for its mount line, or try a write once. Do not loop on it.
2. Read the current target file in full, so the proposal keeps every existing line.
3. Apply only the intended change to that copy in memory. Do not drop, reorder, or reformat unrelated lines.
4. Write the complete result next to the target, with `.proposed` appended to its file name. Examples:
   - `.claude/settings.json` becomes `.claude/settings.json.proposed`
   - `.pre-commit-config.yaml` becomes `.pre-commit-config.yaml.proposed`
   - `pyproject.toml` becomes `pyproject.toml.proposed`
5. Tell the user, in one line, the command to run from the repo root on the host, using relative paths:
   `mv ./<file>.proposed ./<file>`
   The same command works in the devcontainer and on the host, because both see the same project root.
6. Say what the change does in one or two sentences, so the user can check it before copying.
7. Do not retry the failed write. Continue with other work, or ask the user if the change blocks you.

## Rules

- A proposal is always the whole file, never a diff, so `mv` is the only step needed.
- Give the `mv` command without `sudo`. Use relative paths, run from the repo root, so it works in both the devcontainer and on the host. Add `sudo` only if the user says the move fails without it.
- A proposal always sits in the same directory as its target. Never collect proposals in a separate directory.
- After the user moves a proposal into place, it is stale. Delete it only when the user asks, or when you confirm the target now matches it. Use `mv` in the command so no stale copy is left.
- Do not put secrets in a proposal.
