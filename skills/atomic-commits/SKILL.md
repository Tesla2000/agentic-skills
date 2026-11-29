---
name: atomic-commits
description: atomic commit, commit split, split commits, self-contained commit, commit scope, feature commit, rewrite history, rebase, squash, git history, commit message, conventional commit
---

# Atomic commits

- A commit is a complete, usable unit. After it, the project works for the end user as far as that feature goes: it builds, imports cleanly and its tests pass.
- A feature is one commit, even when it has several layers or packages. Do not split a feature by layer (types, then models, then aggregates). Intermediate states of a feature are not ready for the user.
- Split by independent deliverables: separate features, separate config areas, separate submodule pointers. Commits that only make sense together belong together.
- Tests for a feature go in the same commit as the code they cover.
- Package `__init__.py` files are final in the commit that delivers the feature. Do not add stub exports to reach an intermediate state.
- Dependency order still decides commit order between independent deliverables. Put a config change before the code that needs it.
- Config changes (pre-commit, pyproject, lock files, submodule pointers, settings, ignore rules) are their own commits, separate from code.
- Submodule pointer changes are their own commit. Point at the merged commit on the main branch, not at a PR branch.
- Do not keep history that adds code and then removes it in a later commit within the same branch. Net-zero churn is squashed away.
- Commit subjects use `type(scope): summary` in lowercase, imperative, under 72 characters. Types: `feat`, `fix`, `build`, `chore`, `refactor`, `test`, `docs`.
- Commit bodies say why, in short lines. Leave the body out when the subject says it all.
- Rewriting a branch that is already pushed needs the user's explicit approval. Keep a backup branch at the old head before rewriting.
- After a rewrite, the final tree must equal the old head tree. Check with `git diff --stat <old-head> <new-head>`; empty output means identical.
- Do not bypass pre-commit with `--no-verify` unless the user approves it for a specific commit, and say which commit and why.
