# Setup

## Structure

```text
target-project/
  CLAUDE.md
  .claude/
    settings.json
    commands/
  docs/
    tasks/
```

## Install

1. Copy `CLAUDE.md`, `.claude/`, and `docs/` into the target repository.
2. Edit `CLAUDE.md` so the project description, stack, and architecture match the real codebase.
3. Add project-specific refs under `docs/refs/` only when the project needs them.
4. Keep `.claude/settings.local.json` out of git.
5. Run Claude Code from the repository root.
6. Start new work with `/design`, implement with `/execute`, review with `/audit`.

## What to customize

- Project name and product context in `CLAUDE.md`.
- Approved shell commands in `.claude/settings.json`.
- Project-specific architecture, testing, domain, and infrastructure refs.
- Task template fields in `docs/tasks/_template.md`.

## What not to copy from source projects

- Secrets and local env files.
- Private client data.
- Domain-specific specs that do not apply to the new project.
- Generated output.
- Personal Claude settings.
