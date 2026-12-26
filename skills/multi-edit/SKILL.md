---
name: multi-edit
description: multi_edit, multi-edit, mcp__multi-edit__multi_edit, several files, many files, multiple files, one change across files, edit files together, batch edit, atomic edit, all or nothing, parallel checks, slow multi-file edit, rollback, partial write
---

# multi_edit

`mcp__multi-edit__multi_edit` edits several files in one call. It runs the same pre-edit checks as `Edit` and `Write` on every file at once, and writes to disk only what passes. Use it when one change touches more than one file. For a single file, use `Edit` or `Write`.

The tool is registered by the `multi-edit` plugin, so it appears only when that plugin is enabled.

## Input

- `edits`: existing files to change. Each entry has `file_path` and `edits`, a list of `{old_string, new_string, replace_all}`. The replacements for one file apply in order, each to the result of the one before.
- `writes`: files to create or replace whole. Each entry has `file_path` and `content`.
- `atomic`: `true` by default.
- `file_path` is absolute, or relative to the session directory. A file may appear once across `edits` and `writes`, not in both.

## Edit rules

- `old_string` must match exactly once in the file, unless `replace_all` is `true`.
- An empty `old_string` is refused.
- Editing a file that does not exist is refused. Use `writes` to create one.
- `new_string` is inserted literally.

## What runs

For each file, the tool applies the edits in memory and runs the agentic-hooks chain on the resulting text: scope guard, public-class check, any-hook detectors, DTO check and name check. The chain is the same one `Edit` and `Write` run, and the files are checked concurrently.

A file that fails a check is reported with the check's reason. A check that cannot run, exits with an unexpected code, or times out (170 seconds) counts as a failure, never a pass.

## Writing

- `atomic: true` (default): nothing is written unless every file passes. If a write fails part way, the files already written are restored from their originals.
- `atomic: false`: the files that pass are written, and the rest are reported. Use this only when a partial result is acceptable.

A file changed on disk since it was read is refused, not overwritten. File permissions are kept.

## Result

The result is JSON:

```json
{
  "atomic": true,
  "written": 2,
  "not_written": 1,
  "files": [
    { "file_path": "a.py", "written": true, "message": "written" },
    { "file_path": "b.py", "written": false, "message": "<the check's reason>" }
  ]
}
```

If any file was not written, the call is marked as an error and the text says how many files were written. Read `files` for each file's reason.

## Limits

- Each file is replaced with a rename, but the whole call is not crash-safe. If the process dies mid-call, a `<path>.multi-edit-tmp` file may be left behind, and some files may be written.
- A file changed in the short window between its last check and its write is not caught.
- Do not use the tool to get around a check. A file that fails is not written, and the fix is to change the content.
