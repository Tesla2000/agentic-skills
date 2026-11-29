---
name: settings-proposal
description: Use when a project config file (.claude/settings.json, .pre-commit-config.yaml, pyproject.toml, or any file under the project) must change but is read-only, so an Edit or Write fails with "Read-only file system" or EBUSY. Writes the complete intended file to .claude/proposals/ and gives the user a cp command instead of retrying.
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
4. Write the complete result to `.claude/proposals/<target path with "/" replaced by "__">`. Examples:
   - `.claude/settings.json` becomes `.claude/proposals/.claude__settings.json`
   - `.pre-commit-config.yaml` becomes `.claude/proposals/.pre-commit-config.yaml`
   - `pyproject.toml` becomes `.claude/proposals/pyproject.toml`
5. Tell the user, in one line, the exact command to run on the host:
   `cp <full proposal path> <full target path>`
6. Say what the change does in one or two sentences, so the user can check it before copying.
7. Do not retry the failed write. Continue with other work, or ask the user if the change blocks you.

## Rules

- A proposal is always the whole file, never a diff, so `cp` is the only step needed.
- Write proposals only under `.claude/proposals/`.
- After the user copies a proposal, it is stale. Delete it only when the user asks, or when you confirm the target now matches it.
- Do not put secrets in a proposal.
