# Tasks

## Structure

```text
docs/tasks/
  todo/
  next/
  done/
  _template.md
```

Each unit of work is one Markdown file.
The folder is the status.

- `todo/` - queued or not fully designed.
- `next/` - approved and ready for implementation.
- `done/` - shipped and kept as record.

## Workflow

1. New work starts by copying `_template.md` into `todo/0-slug.md`.
2. Design the work with `/design`.
3. When ready, move it to `next/NNN-slug.md`.
4. Implement it with `/execute`.
5. Review the changed surface with `/audit` when risk warrants it.
6. Move it to `done/NNN-slug.md` after acceptance.

Numbers are one sequence across `next/` and `done/`, zero-padded to three digits.

## Rules

- Keep task files concise.
- Put durable architecture rules in `docs/refs/`, not in task files.
- Do not leave stale implementation notes in production code.
- A task is done only when its acceptance checks are true.

