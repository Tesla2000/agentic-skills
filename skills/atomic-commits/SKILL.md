---
name: atomic-commits
description: atomic commit, commit split, split commits, self-contained commit, commit scope, rewrite history, rebase, squash, git history, commit message, scoped commit, conventional commit
---

# Atomic commits

- One commit holds one scope. A scope is a single concern: a package, a tool config, a submodule pointer, a dependency lock, or one feature.
- Every commit leaves the tree working: its own tests pass and it imports cleanly. A commit that only makes sense with a later commit is wrong.
- A commit includes the tests for the code it adds. Tests and code for one scope go together, not in a separate commit.
- Dependency order decides commit order. Shared types and leaf modules come before the code that imports them.
- Package `__init__.py` files that re-export are part of the commit that adds their exports. An earlier commit carries only the exports that exist at that point.
- Config changes (pre-commit, pyproject, lock files, submodule pointers, settings, ignore rules) are their own commits, separate from code.
- Submodule pointer changes are their own commit. Point at the merged commit on the main branch, not at a PR branch.
- Do not keep history that adds code and then removes it in a later commit within the same branch. Net-zero churn is squashed away.
- Commit subjects use `type(scope): summary` in lowercase, imperative, under 72 characters. Types: `feat`, `fix`, `build`, `chore`, `refactor`, `test`, `docs`.
- Commit bodies say why, in short lines. Leave the body out when the subject says it all.
- Rewriting a branch that is already pushed needs the user's explicit approval. Keep a backup branch at the old head before rewriting.
- After a rewrite, the final tree must equal the old head tree. Check with `git diff --stat <old-head> <new-head>`; empty output means identical.
- Do not bypass pre-commit with `--no-verify` unless the user approves it for a specific commit, and say which commit and why.
